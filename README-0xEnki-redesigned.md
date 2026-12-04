<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1280 320" width="1280" height="320">
  <defs>
    <linearGradient id="bgGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#03060A"/>
      <stop offset="50%" stop-color="#0A1F17"/>
      <stop offset="100%" stop-color="#03060A"/>
    </linearGradient>
    
    <linearGradient id="titleGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#7FFFC4"/>
      <stop offset="50%" stop-color="#FFFFFF"/>
      <stop offset="100%" stop-color="#00C97B"/>
    </linearGradient>
    
    <linearGradient id="lineGrad" x1="0" y1="0" x2="1" y2="0">
      <stop offset="0%" stop-color="#00C97B" stop-opacity="0"/>
      <stop offset="50%" stop-color="#7FFFC4" stop-opacity="1"/>
      <stop offset="100%" stop-color="#00C97B" stop-opacity="0"/>
    </linearGradient>
    
    <filter id="glow">
      <feGaussianBlur stdDeviation="3" result="coloredBlur"/>
      <feMerge>
        <feMergeNode in="coloredBlur"/>
        <feMergeNode in="SourceGraphic"/>
      </feMerge>
    </filter>
    
    <filter id="softGlow">
      <feGaussianBlur stdDeviation="6"/>
    </filter>
    
    <pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse">
      <path d="M 40 0 L 0 0 0 40" fill="none" stroke="#0A1F17" stroke-width="0.5" opacity="0.5"/>
    </pattern>
  </defs>
  
  <!-- Background -->
  <rect width="1280" height="320" fill="url(#bgGrad)"/>
  <rect width="1280" height="320" fill="url(#grid)"/>
  
  <!-- Matrix rain columns -->
  ... multiple columns with animated characters
  
  <!-- Title -->
  <text x="640" y="165" text-anchor="middle" font-family="'JetBrains Mono', 'Fira Code', 'Consolas', monospace" font-size="96" font-weight="700" fill="url(#titleGrad)" filter="url(#glow)">0xEnki</text>
  
  <!-- Subtitle -->
  <text x="640" y="215" ...>ENGINEERING THE SYSTEM BEHIND THE SCREEN</text>
  
  <!-- Decorative lines -->
  ...
</svg>
