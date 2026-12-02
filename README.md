<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 900 220" width="100%" height="220">
  <defs>
    <linearGradient id="bgGrad" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#070b14" />
      <stop offset="50%" stop-color="#0d1629" />
      <stop offset="100%" stop-color="#09131e" />
    </linearGradient>
    <linearGradient id="cyberLine" x1="0%" y1="0%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#00e5ff" stop-opacity="0" />
      <stop offset="50%" stop-color="#00e5ff" stop-opacity="0.9" />
      <stop offset="100%" stop-color="#7c4dff" stop-opacity="0" />
    </linearGradient>
    <radialGradient id="radarGlow" cx="50%" cy="50%" r="50%">
      <stop offset="0%" stop-color="#00e5ff" stop-opacity="0.25" />
      <stop offset="100%" stop-color="#00e5ff" stop-opacity="0" />
    </radialGradient>
  </defs>

  <rect width="900" height="220" rx="16" fill="url(#bgGrad)" stroke="#1e293b" stroke-width="1.5" />

  <g stroke="#162238" stroke-width="1">
    <line x1="0" y1="55" x2="900" y2="55" />
    <line x1="0" y1="110" x2="900" y2="110" />
    <line x1="0" y1="165" x2="900" y2="165" />
    <line x1="225" y1="0" x2="225" y2="220" />
    <line x1="450" y1="0" x2="450" y2="220" />
    <line x1="675" y1="0" x2="675" y2="220" />
  </g>

  <circle cx="120" cy="110" r="72" fill="url(#radarGlow)" />
  <circle cx="120" cy="110" r="68" fill="none" stroke="#00e5ff" stroke-opacity="0.35" stroke-width="1.2" />
  <circle cx="120" cy="110" r="44" fill="none" stroke="#00e5ff" stroke-opacity="0.25" stroke-width="1" stroke-dasharray="4 4" />
  <circle cx="120" cy="110" r="20" fill="none" stroke="#00e5ff" stroke-opacity="0.4" stroke-width="1" />
  <circle cx="120" cy="110" r="4" fill="#00e5ff" />

  <g transform="translate(120, 110)">
    <line x1="0" y1="0" x2="66" y2="0" stroke="#00e5ff" stroke-width="2.5" stroke-linecap="round">
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="4s" repeatCount="indefinite" />
    </line>
    <path d="M 0 0 L 66 0 A 66 66 0 0 0 46 -47 Z" fill="#00e5ff" fill-opacity="0.14">
      <animateTransform attributeName="transform" type="rotate" from="0" to="360" dur="4s" repeatCount="indefinite" />
    </path>
  </g>

  <circle cx="148" cy="82" r="3.5" fill="#38bdf8">
    <animate attributeName="opacity" values="0.2;1;0.2" dur="2s" repeatCount="indefinite" />
  </circle>
  <circle cx="95" cy="135" r="3.5" fill="#a855f7">
    <animate attributeName="opacity" values="1;0.2;1" dur="2.6s" repeatCount="indefinite" />
  </circle>

  <text x="235" y="72" fill="#f8fafc" font-family="Segoe UI, Arial, sans-serif" font-size="26" font-weight="700" letter-spacing="0.5">
    KHALED ABDELGALIL
  </text>
  <text x="235" y="102" fill="#38bdf8" font-family="Consolas, monospace" font-size="14">
    CYBERSECURITY // NETWORK DEFENSE // CLOUD &amp; SOC
  </text>

  <line x1="235" y1="126" x2="860" y2="126" stroke="#1e293b" stroke-width="2" />
  <rect x="235" y="123" width="90" height="6" rx="3" fill="url(#cyberLine)">
    <animate attributeName="x" values="235;770;235" dur="4.5s" repeatCount="indefinite" />
  </rect>

  
  <g font-family="Consolas, monospace" font-size="11.5">
    <rect x="235" y="148" width="195" height="30" rx="8" fill="#0f1e36" stroke="#0284c7" stroke-width="1" />
    <circle cx="251" cy="163" r="4" fill="#22d3ee">
      <animate attributeName="r" values="3;5;3" dur="1.8s" repeatCount="indefinite" />
    </circle>
    <text x="263" y="167" fill="#e0f2fe">PACKET MONITOR: ON</text>

    <rect x="442" y="148" width="205" height="30" rx="8" fill="#171433" stroke="#7c3aed" stroke-width="1" />
    <circle cx="458" cy="163" r="4" fill="#c084fc">
      <animate attributeName="r" values="3;5;3" dur="2.2s" repeatCount="indefinite" />
    </circle>
    <text x="470" y="167" fill="#f3e8ff">THREAT ANALYSIS: LIVE</text>

    <rect x="659" y="148" width="200" height="30" rx="8" fill="#0d2626" stroke="#0d9488" stroke-width="1" />
    <circle cx="675" cy="163" r="4" fill="#2dd4bf">
      <animate attributeName="r" values="3;5;3" dur="1.5s" repeatCount="indefinite" />
    </circle>
    <text x="687" y="167" fill="#ccfbf1">CLOUD DEFENSE: READY</text>
  </g>
</svg>
