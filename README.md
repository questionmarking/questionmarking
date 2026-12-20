<!-- assets/banner.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 240" width="100%">
  <defs>
    <linearGradient id="bg" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#0a0a0a"/>
      <stop offset="100%" stop-color="#1a1a1a"/>
    </linearGradient>
    <linearGradient id="gold" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#a68a5b"/>
      <stop offset="50%" stop-color="#d4c5a0"/>
      <stop offset="100%" stop-color="#a68a5b"/>
    </linearGradient>
    <filter id="glow">
      <feGaussianBlur stdDeviation="2.5" result="b"/>
      <feMerge><feMergeNode in="b"/><feMergeNode in="SourceGraphic"/></feMerge>
    </filter>
  </defs>

  <rect width="900" height="240" fill="url(#bg)"/>

  <!-- Grille discrète -->
  <g stroke="#ffffff" stroke-opacity="0.035" stroke-width="1">
    <line x1="0" y1="60" x2="900" y2="60"/>
    <line x1="0" y1="120" x2="900" y2="120"/>
    <line x1="0" y1="180" x2="900" y2="180"/>
    <line x1="150" y1="0" x2="150" y2="240"/>
    <line x1="450" y1="0" x2="450" y2="240"/>
    <line x1="750" y1="0" x2="750" y2="240"/>
  </g>

  <!-- Emblème YoRHa (watermark) -->
  <g transform="translate(750,120)" opacity="0.13">
    <circle cx="0" cy="0" r="82" fill="none" stroke="#d4c5a0" stroke-width="1.5"/>
    <circle cx="0" cy="0" r="62" fill="none" stroke="#d4c5a0" stroke-width="1"/>
    <path d="M0,-72 L62,36 L-62,36 Z" fill="none" stroke="#d4c5a0" stroke-width="1.5"/>
    <path d="M0,72 L62,-36 L-62,-36 Z" fill="none" stroke="#d4c5a0" stroke-width="0.8" opacity="0.5"/>
    <circle cx="0" cy="0" r="18" fill="#d4c5a0"/>
  </g>

  <!-- Coins -->
  <g stroke="#d4c5a0" stroke-width="1.5" fill="none" opacity="0.7">
    <path d="M30,30 L30,52 M30,30 L52,30"/>
    <path d="M870,30 L870,52 M870,30 L848,30"/>
    <path d="M30,210 L30,188 M30,210 L52,210"/>
    <path d="M870,210 L870,188 M870,210 L848,210"/>
  </g>

  <!-- Titre -->
  <text x="450" y="118" text-anchor="middle"
        font-family="'Futura','Century Gothic','Trebuchet MS',sans-serif"
        font-size="72" font-weight="300" letter-spacing="20"
        fill="#e8e6df" filter="url(#glow)">2B</text>

  <line x1="360" y1="140" x2="540" y2="140" stroke="url(#gold)" stroke-width="1"/>

  <text x="450" y="168" text-anchor="middle"
        font-family="'Futura','Century Gothic',sans-serif"
        font-size="11" letter-spacing="7"
        fill="#d4c5a0">YORHA · No.2 · TYPE B</text>

  <text x="450" y="206" text-anchor="middle"
        font-family="'Courier New',monospace"
        font-size="13" letter-spacing="2" fill="#8a8a8a"
        font-style="italic">"Emotions are prohibited."</text>
</svg>

<!-- assets/quotes.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 620 110" width="100%">
  <rect width="620" height="110" fill="#0a0a0a"/>
  <rect x="0" y="0" width="3" height="110" fill="#d4c5a0"/>
  <rect x="617" y="0" width="3" height="110" fill="#d4c5a0"/>

  <text x="24" y="30" font-family="'Courier New',monospace"
        font-size="11" fill="#d4c5a0" letter-spacing="3">// POD 042 · INCOMING TRANSMISSION</text>
  <line x1="24" y1="40" x2="596" y2="40" stroke="#d4c5a0" stroke-width="0.5" opacity="0.4"/>

  <text x="24" y="76" font-family="'Futura','Century Gothic',sans-serif"
        font-size="20" letter-spacing="3" fill="#e8e6df">
    "Glory to Mankind."
    <animate attributeName="opacity" dur="8s" repeatCount="indefinite"
             values="1;1;0;0" keyTimes="0;0.24;0.25;1"/>
  </text>

  <text x="24" y="76" font-family="'Futura','Century Gothic',sans-serif"
        font-size="20" letter-spacing="3" fill="#e8e6df" opacity="0">
    "Emotions are prohibited."
    <animate attributeName="opacity" dur="8s" repeatCount="indefinite"
             values="0;0;1;1;0;0" keyTimes="0;0.24;0.25;0.49;0.5;1"/>
  </text>

  <text x="24" y="76" font-family="'Futura','Century Gothic',sans-serif"
        font-size="20" letter-spacing="3" fill="#e8e6df" opacity="0">
    "This cannot continue."
    <animate attributeName="opacity" dur="8s" repeatCount="indefinite"
             values="0;0;1;1;0;0" keyTimes="0;0.49;0.5;0.74;0.75;1"/>
  </text>

  <text x="24" y="76" font-family="'Futura','Century Gothic',sans-serif"
        font-size="20" letter-spacing="3" fill="#e8e6df" opacity="0">
    "We will be together, forever."
    <animate attributeName="opacity" dur="8s" repeatCount="indefinite"
             values="0;0;1;1" keyTimes="0;0.74;0.75;1"/>
  </text>

  <text x="24" y="98" font-family="'Courier New',monospace"
        font-size="10" fill="#555" letter-spacing="2">SIGNAL · STABLE // 2B ONLINE</text>
</svg>

<!-- assets/stats.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 220" width="100%">
  <rect width="460" height="220" fill="#0a0a0a"/>
  <rect x="10" y="10" width="440" height="200" fill="none" stroke="#d4c5a0" stroke-width="1" opacity="0.35"/>
  <rect x="16" y="16" width="428" height="188" fill="none" stroke="#d4c5a0" stroke-width="0.5" opacity="0.2"/>

  <g fill="#d4c5a0">
    <rect x="10" y="10" width="10" height="1.5"/>
    <rect x="10" y="10" width="1.5" height="10"/>
    <rect x="440" y="10" width="10" height="1.5"/>
    <rect x="448.5" y="10" width="1.5" height="10"/>
    <rect x="10" y="208.5" width="10" height="1.5"/>
    <rect x="10" y="200" width="1.5" height="10"/>
    <rect x="440" y="208.5" width="10" height="1.5"/>
    <rect x="448.5" y="200" width="1.5" height="10"/>
  </g>

  <text x="30" y="40" font-family="'Courier New',monospace"
        font-size="11" fill="#d4c5a0" letter-spacing="3">// UNIT 2B — STATUS REPORT</text>
  <line x1="30" y1="48" x2="430" y2="48" stroke="#d4c5a0" stroke-width="0.5" opacity="0.4"/>

  <!-- Combat -->
  <text x="30" y="78" font-family="'Futura',sans-serif" font-size="11" fill="#8a8a8a" letter-spacing="2">COMBAT</text>
  <rect x="130" y="68" width="260" height="10" fill="#1a1a1a"/>
  <rect x="130" y="68" width="234" height="10" fill="#e8e6df"/>
  <text x="400" y="78" font-family="'Courier New',monospace" font-size="11" fill="#e8e6df">90</text>

  <!-- Hacking -->
  <text x="30" y="108" font-family="'Futura',sans-serif" font-size="11" fill="#8a8a8a" letter-spacing="2">HACKING</text>
  <rect x="130" y="98" width="260" height="10" fill="#1a1a1a"/>
  <rect x="130" y="98" width="182" height="10" fill="#e8e6df"/>
  <text x="400" y="108" font-family="'Courier New',monospace" font-size="11" fill="#e8e6df">70</text>

  <!-- Loyalty -->
  <text x="30" y="138" font-family="'Futura',sans-serif" font-size="11" fill="#8a8a8a" letter-spacing="2">LOYALTY</text>
  <rect x="130" y="128" width="260" height="10" fill="#1a1a1a"/>
  <rect x="130" y="128" width="260" height="10" fill="#d4c5a0"/>
  <text x="400" y="138" font-family="'Courier New',monospace" font-size="11" fill="#d4c5a0">100</text>

  <!-- Emotions -->
  <text x="30" y="168" font-family="'Futura',sans-serif" font-size="11" fill="#8a8a8a" letter-spacing="2">EMOTIONS</text>
  <rect x="130" y="158" width="260" height="10" fill="#1a1a1a"/>
  <rect x="130" y="158" width="4" height="10" fill="#ff3d3d"/>
  <text x="400" y="168" font-family="'Courier New',monospace" font-size="11" fill="#ff3d3d">NULL</text>

  <line x1="30" y1="186" x2="430" y2="186" stroke="#d4c5a0" stroke-width="0.5" opacity="0.3"/>
  <text x="30" y="202" font-family="'Courier New',monospace" font-size="9" fill="#555" letter-spacing="2">SYSTEM · READY // YORHA E-UNIT</text>
</svg>

<!-- assets/divider.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 40" width="100%" preserveAspectRatio="none">
  <line x1="0" y1="20" x2="380" y2="20" stroke="#d4c5a0" stroke-width="0.5" opacity="0.5"/>
  <line x1="520" y1="20" x2="900" y2="20" stroke="#d4c5a0" stroke-width="0.5" opacity="0.5"/>

  <g transform="translate(450,20)">
    <circle cx="0" cy="0" r="10" fill="none" stroke="#d4c5a0" stroke-width="1"/>
    <circle cx="0" cy="0" r="6" fill="none" stroke="#d4c5a0" stroke-width="0.5" opacity="0.6"/>
    <path d="M-10,0 L10,0 M0,-10 L0,10" stroke="#d4c5a0" stroke-width="0.8"/>
    <circle cx="0" cy="0" r="2.5" fill="#d4c5a0"/>
  </g>
</svg>

<!-- assets/profile-card.svg -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 150" width="100%">
  <defs>
    <clipPath id="avatar"><rect x="34" y="37" width="76" height="76"/></clipPath>
  </defs>

  <rect width="520" height="150" fill="#0a0a0a"/>
  <rect x="10" y="10" width="500" height="130" fill="none" stroke="#d4c5a0" stroke-width="1" opacity="0.4"/>

  <!-- Avatar -->
  <image x="34" y="37" width="76" height="76" clip-path="url(#avatar)"
         href="https://avatars.githubusercontent.com/u/TON_ID"/>
  <g stroke="#d4c5a0" stroke-width="1.2" fill="none">
    <path d="M28,31 L28,43 M28,31 L40,31"/>
    <path d="M116,31 L116,43 M116,31 L104,31"/>
    <path d="M28,119 L28,107 M28,119 L40,119"/>
    <path d="M116,119 L116,107 M116,119 L104,119"/>
  </g>

  <text x="132" y="62" font-family="'Futura','Century Gothic',sans-serif"
        font-size="20" letter-spacing="4" fill="#e8e6df">YORHA · 2B</text>
  <text x="132" y="84" font-family="'Courier New',monospace"
        font-size="12" fill="#d4c5a0" letter-spacing="2">@ton_username</text>
  <line x1="132" y1="94" x2="480" y2="94" stroke="#d4c5a0" stroke-width="0.5" opacity="0.3"/>
  <text x="132" y="112" font-family="'Futura',sans-serif"
        font-size="11" fill="#8a8a8a" letter-spacing="3">FULL-STACK DEVELOPER</text>
  <text x="132" y="130" font-family="'Courier New',monospace"
        font-size="10" fill="#555" font-style="italic">"Glory to Mankind."</text>
</svg>

<!-- README.md -->
<p align="center">
  <img src="assets/banner.svg" alt="banner" width="100%" />
</p>

<p align="center">
  <img src="assets/quotes.svg" alt="quotes" width="70%" />
</p>

<br/>

<p align="center">
  <img src="assets/profile-card.svg" alt="profile" width="60%" />
</p>

<p align="center">
  <img src="assets/divider.svg" alt="divider" width="60%" />
</p>

<p align="center">
  <img src="assets/stats.svg" alt="stats" width="55%" />
</p>

<p align="center">
  <img src="assets/divider.svg" alt="divider" width="60%" />
</p>

<p align="center">
  <em>"We're going to be together, forever."</em><br/>
  <sub>— YoRHa No.2 Type B</sub>
</p>
