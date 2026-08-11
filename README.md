# README
Mi primer repositorio en GitHub
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>IA y Big Data en la Comunicación — Semana 1</title>
  <style>
    /* ── Reset & Base ── */
    *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
    html { scroll-behavior:smooth; }
    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      min-height: 100vh;
      background: linear-gradient(135deg, #0f0c29 0%, #302b63 40%, #24243e 100%);
      color: #e0e0f0;
      line-height: 1.65;
      overflow-x: hidden;
    }

    /* ── Animated blobs ── */
    .blob {
      position: fixed;
      border-radius: 50%;
      filter: blur(90px);
      opacity: .35;
      z-index: 0;
      pointer-events: none;
    }
    .blob-1 { width:520px; height:520px; background:#7f5af0; top:-120px; left:-100px; animation: float1 18s ease-in-out infinite; }
    .blob-2 { width:440px; height:440px; background:#2cb67d; bottom:-80px; right:-60px; animation: float2 22s ease-in-out infinite; }
    .blob-3 { width:360px; height:360px; background:#e53170; top:40%; left:55%; animation: float3 20s ease-in-out infinite; }
    .blob-4 { width:300px; height:300px; background:#3da9fc; top:70%; left:10%; animation: float1 25s ease-in-out infinite reverse; }

    @keyframes float1 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(60px,40px) scale(1.12)} }
    @keyframes float2 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(-50px,-35px) scale(1.08)} }
    @keyframes float3 { 0%,100%{transform:translate(0,0) scale(1)} 50%{transform:translate(30px,-50px) scale(1.1)} }

    /* ── Glass card ── */
    .glass {
      background: rgba(255,255,255,.07);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(255,255,255,.13);
      border-radius: 18px;
      box-shadow: 0 8px 32px rgba(0,0,0,.25);
    }
    .glass-strong {
      background: rgba(255,255,255,.11);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid rgba(255,255,255,.18);
      border-radius: 18px;
      box-shadow: 0 8px 32px rgba(0,0,0,.3);
    }

    /* ── Container ── */
    .container { max-width:1100px; margin:0 auto; padding:0 24px; position:relative; z-index:1; }
    section { padding: 80px 0; }
    .section-label {
      display:inline-block;
      font-size:.72rem;
      font-weight:700;
      letter-spacing:.14em;
      text-transform:uppercase;
      color:#7f5af0;
      background:rgba(127,90,240,.12);
      padding:5px 14px;
      border-radius:6px;
      margin-bottom:14px;
    }
    .section-title {
      font-size: clamp(1.75rem,4vw,2.6rem);
      font-weight:700;
      line-height:1.15;
      margin-bottom:18px;
      background: linear-gradient(90deg,#e0e0f0,#a0a0d0);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
    }
    .section-subtitle {
      font-size:1.05rem;
      color:rgba(224,224,240,.7);
      max-width:680px;
      margin-bottom:36px;
    }

    /* ── HERO ── */
    .hero {
      min-height:100vh;
      display:flex;
      align-items:center;
      justify-content:center;
      text-align:center;
      padding:60px 24px;
      position:relative;
      z-index:1;
    }
    .hero-inner { max-width:780px; }
    .hero-badge {
      display:inline-block;
      font-size:.7rem;
      font-weight:700;
      letter-spacing:.16em;
      text-transform:uppercase;
      color:#2cb67d;
      background:rgba(44,182,125,.12);
      border:1px solid rgba(44,182,125,.25);
      padding:6px 18px;
      border-radius:30px;
      margin-bottom:28px;
    }
    .hero h1 {
      font-size: clamp(2.4rem,6vw,4.2rem);
      font-weight:800;
      line-height:1.05;
      margin-bottom:24px;
      background: linear-gradient(135deg,#fff 0%,#7f5af0 50%,#2cb67d 100%);
      -webkit-background-clip:text;
      -webkit-text-fill-color:transparent;
    }
    .hero-hook {
      font-size: clamp(1.2rem,3vw,1.8rem);
      font-weight:600;
      color:rgba(224,224,240,.85);
      margin-bottom:20px;
    }
    .hero-hook em {
      font-style:normal;
      color:#e53170;
    }
    .hero-desc {
      font-size:1rem;
      color:rgba(224,224,240,.55);
      max-width:540px;
      margin:0 auto;
    }
    .hero-scroll {
      margin-top:48px;
      display:inline-flex;
      align-items:center;
      gap:8px;
      font-size:.78rem;
      font-weight:600;
      letter-spacing:.08em;
      text-transform:uppercase;
      color:rgba(224,224,240,.5);
      animation: bounce 2s ease-in-out infinite;
    }
    .hero-scroll svg { width:18px; height:18px; stroke:rgba(224,224,240,.4); }
    @keyframes bounce { 0%,100%{transform:translateY(0)} 50%{transform:translateY(8px)} }

    /* ── Definition ── */
    .def-card {
      padding:48px 44px;
      text-align:center;
    }
    .def-card p {
      font-size: clamp(1.05rem,2.2vw,1.35rem);
      font-weight:500;
      line-height:1.6;
      max-width:720px;
      margin:0 auto;
    }
    .def-card p strong {
      color:#7f5af0;
      -webkit-text-fill-color:#7f5af0;
    }

    /* ── Timeline ── */
    .timeline { position:relative; padding:20px 0; }
    .timeline::before {
      content:'';
      position:absolute;
      left:24px;
      top:0; bottom:0;
      width:2px;
      background:linear-gradient(to bottom,#7f5af0,#2cb67d,#e53170);
      border-radius:2px;
    }
    .tl-item {
      position:relative;
      padding-left:68px;
      margin-bottom:36px;
    }
    .tl-dot {
      position:absolute;
      left:14px;
      top:6px;
      width:22px; height:22px;
      border-radius:50%;
      border:3px solid;
      background:#1a1a2e;
    }
    .tl-item:nth-child(1) .tl-dot { border-color:#7f5af0; }
    .tl-item:nth-child(2) .tl-dot { border-color:#5e5ce6; }
    .tl-item:nth-child(3) .tl-dot { border-color:#2cb67d; }
    .tl-item:nth-child(4) .tl-dot { border-color:#3da9fc; }
    .tl-item:nth-child(5) .tl-dot { border-color:#e53170; }
    .tl-year {
      font-size:.78rem;
      font-weight:700;
      letter-spacing:.1em;
      text-transform:uppercase;
      margin-bottom:4px;
    }
    .tl-item:nth-child(1) .tl-year { color:#7f5af0; }
    .tl-item:nth-child(2) .tl-year { color:#5e5ce6; }
    .tl-item:nth-child(3) .tl-year { color:#2cb67d; }
    .tl-item:nth-child(4) .tl-year { color:#3da9fc; }
    .tl-item:nth-child(5) .tl-year { color:#e53170; }
    .tl-text { font-size:.97rem; color:rgba(224,224,240,.78); }

    /* ── Comparison cards ── */
    .comp-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
      gap:20px;
    }
    .comp-card { padding:32px 26px; transition:transform .3s,box-shadow .3s; }
    .comp-card:hover { transform:translateY(-5px); box-shadow:0 14px 44px rgba(0,0,0,.35); }
    .comp-icon {
      width:48px; height:48px;
      border-radius:12px;
      display:flex; align-items:center; justify-content:center;
      font-size:1.4rem;
      margin-bottom:16px;
    }
    .comp-card:nth-child(1) .comp-icon { background:rgba(127,90,240,.18); }
    .comp-card:nth-child(2) .comp-icon { background:rgba(61,169,252,.18); }
    .comp-card:nth-child(3) .comp-icon { background:rgba(44,182,125,.18); }
    .comp-card:nth-child(4) .comp-icon { background:rgba(229,49,112,.18); }
    .comp-card h3 { font-size:1.1rem; font-weight:700; margin-bottom:8px; }
    .comp-card p { font-size:.88rem; color:rgba(224,224,240,.65); line-height:1.55; }

    /* ── App grid ── */
    .app-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
      gap:18px;
    }
    .app-card { padding:28px 22px; text-align:center; transition:transform .3s; }
    .app-card:hover { transform:translateY(-4px); }
    .app-icon {
      font-size:1.8rem;
      margin-bottom:12px;
      display:block;
    }
    .app-card h3 { font-size:.92rem; font-weight:700; margin-bottom:6px; }
    .app-card p { font-size:.8rem; color:rgba(224,224,240,.58); line-height:1.45; }

    /* ── Tool categories ── */
    .tool-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
      gap:20px;
    }
    .tool-card {
      padding:30px 24px;
      cursor:pointer;
      transition:transform .3s, box-shadow .3s;
    }
    .tool-card:hover { transform:translateY(-5px); box-shadow:0 14px 44px rgba(0,0,0,.35); }
    .tool-card h3 { font-size:1rem; font-weight:700; margin-bottom:10px; display:flex; align-items:center; gap:8px; }
    .tool-card .task { font-size:.85rem; color:rgba(224,224,240,.7); margin-bottom:8px; }
    .tool-card .example {
      font-size:.8rem;
      color:rgba(224,224,240,.5);
      padding-top:10px;
      border-top:1px solid rgba(255,255,255,.08);
      line-height:1.5;
    }
    .tool-card .example strong { color:#2cb67d; -webkit-text-fill-color:#2cb67d; }

    /* ── Analytics ── */
    .metrics-row {
      display:flex;
      flex-wrap:wrap;
      gap:16px;
      margin-bottom:28px;
    }
    .metric-tag {
      padding:8px 18px;
      border-radius:10px;
      font-size:.85rem;
      font-weight:600;
      background:rgba(127,90,240,.12);
      border:1px solid rgba(127,90,240,.25);
      color:#c0b0f8;
    }
    .privacy-note {
      padding:22px 28px;
      border-left:4px solid #e53170;
      background:rgba(229,49,112,.08);
      border-radius:0 12px 12px 0;
      margin-top:24px;
    }
    .privacy-note strong { color:#e53170; }
    .privacy-note p { font-size:.9rem; color:rgba(224,224,240,.72); }

    /* ── Risk cards ── */
    .risk-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:18px;
    }
    .risk-card {
      padding:26px 22px;
      border-left:4px solid #ff6b6b;
      background:rgba(255,107,107,.06);
      border-radius:0 14px 14px 0;
      transition:transform .3s;
    }
    .risk-card:hover { transform:translateY(-3px); }
    .risk-card h3 { font-size:.95rem; font-weight:700; color:#ff8a8a; margin-bottom:6px; }
    .risk-card .rec {
      font-size:.82rem;
      color:rgba(224,224,240,.6);
      line-height:1.5;
      margin-top:8px;
      padding-top:8px;
      border-top:1px solid rgba(255,255,255,.06);
    }
    .risk-card .rec strong { color:#2cb67d; -webkit-text-fill-color:#2cb67d; }

    /* ── Chatbot section ── */
    .chat-intro { font-size:.97rem; color:rgba(224,224,240,.72); max-width:720px; margin-bottom:36px; }
    .practice-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:24px;
    }
    .practice-block { padding:32px 28px; }
    .practice-block.good {
      border:1px solid rgba(44,182,125,.3);
      background:rgba(44,182,125,.06);
    }
    .practice-block.bad {
      border:1px solid rgba(229,49,112,.3);
      background:rgba(229,49,112,.06);
    }
    .practice-block h3 {
      font-size:1.05rem;
      font-weight:700;
      margin-bottom:14px;
      display:flex; align-items:center; gap:8px;
    }
    .practice-block.good h3 { color:#2cb67d; }
    .practice-block.bad h3 { color:#e53170; }
    .practice-block ul { list-style:none; padding:0; }
    .practice-block ul li {
      font-size:.9rem;
      color:rgba(224,224,240,.7);
      padding:6px 0;
      padding-left:22px;
      position:relative;
      line-height:1.5;
    }
    .practice-block ul li::before {
      content:'';
      position:absolute;
      left:0; top:13px;
      width:8px; height:8px;
      border-radius:50%;
    }
    .practice-block.good ul li::before { background:#2cb67d; }
    .practice-block.bad ul li::before { background:#e53170; }

    /* ── Accessibility ── */
    .acc-list { list-style:none; padding:0; }
    .acc-list li {
      padding:14px 0;
      border-bottom:1px solid rgba(255,255,255,.06);
      font-size:.93rem;
      color:rgba(224,224,240,.75);
      display:flex; align-items:flex-start; gap:12px;
    }
    .acc-list li::before {
      content:'♿';
      flex-shrink:0;
      font-size:1rem;
    }

    /* ── UNESCO ── */
    .unesco-grid {
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
      gap:16px;
    }
    .unesco-card {
      padding:24px 20px;
      text-align:center;
      transition:transform .3s;
    }
    .unesco-card:hover { transform:translateY(-4px); }
    .unesco-card .icon { font-size:1.6rem; margin-bottom:10px; display:block; }
    .unesco-card h3 { font-size:.92rem; font-weight:700; margin-bottom:6px; }
    .unesco-card p { font-size:.8rem; color:rgba(224,224,240,.55); }

    /* ── Reflection ── */
    .reflect-card {
      padding:52px 48px;
      text-align:center;
    }
    .reflect-card blockquote {
      font-size: clamp(1.1rem,2.5vw,1.5rem);
      font-weight:600;
      font-style:italic;
      line-height:1.55;
      max-width:640px;
      margin:0 auto;
      color:rgba(224,224,240,.9);
    }
    .reflect-card blockquote em {
      font-style:normal;
      color:#7f5af0;
      -webkit-text-fill-color:#7f5af0;
    }

    /* ── Footer ── */
    footer {
      position:relative;
      z-index:1;
      text-align:center;
      padding:40px 24px 36px;
      border-top:1px solid rgba(255,255,255,.08);
    }
    footer p {
      font-size:.82rem;
      color:rgba(224,224,240,.4);
      letter-spacing:.04em;
    }
    footer p strong {
      color:rgba(224,224,240,.65);
      -webkit-text-fill-color:rgba(224,224,240,.65);
    }

    /* ── Responsive ── */
    @media(max-width:640px){
      .def-card { padding:32px 22px; }
      .comp-grid { grid-template-columns:1fr; }
      .app-grid { grid-template-columns:repeat(2,1fr); }
      .tool-grid { grid-template-columns:1fr; }
      .risk-grid { grid-template-columns:1fr; }
      .practice-grid { grid-template-columns:1fr; }
      .timeline::before { left:16px; }
      .tl-item { padding-left:52px; }
      .tl-dot { left:6px; }
      .reflect-card { padding:36px 24px; }
    }
  </style>
</head>
<body>

  <!-- Blobs -->
  <div class="blob blob-1"></div>
  <div class="blob blob-2"></div>
  <div class="blob blob-3"></div>
  <div class="blob blob-4"></div>

  <!-- ═══════ HERO ═══════ -->
  <section class="hero">
    <div class="hero-inner">
      <span class="hero-badge">Semana 1</span>
      <h1>Fundamentos de IA y Big Data en la Comunicación</h1>
      <p class="hero-hook">¿<em>Humano</em>, IA o <em>ambos</em>?</p>
      <p class="hero-desc">Introducción a la IA: conceptos, historia, aplicaciones y herramientas para transformar la comunicación y el diseño.</p>
      <span class="hero-scroll">
        Explora
        <svg viewBox="0 0 24 24" fill="none" stroke-width="2" stroke-linecap="round"><path d="M12 5v14M5 12l7 7 7-7"/></svg>
      </span>
    </div>
  </section>

  <!-- ═══════ ¿Qué es la IA? ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Definición</span>
      <h2 class="section-title">¿Qué es la inteligencia artificial?</h2>
      <div class="glass-strong def-card">
        <p>Sistemas capaces de realizar tareas asociadas con <strong>reconocimiento de patrones</strong>, <strong>predicción</strong>, <strong>generación de contenido</strong> o <strong>toma de decisiones asistida</strong>.</p>
      </div>
    </div>
  </section>

  <!-- ═══════ Evolución histórica ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Historia</span>
      <h2 class="section-title">Evolución histórica de la IA</h2>
      <p class="section-subtitle">Desde la curiosidad académica hasta las herramientas que usamos cada día.</p>
      <div class="timeline">
        <div class="tl-item">
          <div class="tl-dot"></div>
          <div class="tl-year">Años 50</div>
          <p class="tl-text"><strong>Surgimiento del campo.</strong> Alan Turing plantea la pregunta fundamental y los pioneros comienzan a soñar con máquinas inteligentes.</p>
        </div>
        <div class="tl-item">
          <div class="tl-dot"></div>
          <div class="tl-year">Años 70–80</div>
          <p class="tl-text"><strong>Sistemas expertos.</strong> Reglas codificadas a mano simulan el razonamiento de especialistas en dominios acotados.</p>
        </div>
        <div class="tl-item">
          <div class="tl-dot"></div>
          <div class="tl-year">Años 2000+</div>
          <p class="tl-text"><strong>Aprendizaje automático (machine learning).</strong> Los algoritmos aprenden patrones directamente de los datos, sin reglas explícitas.</p>
        </div>
        <div class="tl-item">
          <div class="tl-dot"></div>
          <div class="tl-year">Años 2010+</div>
          <p class="tl-text"><strong>Big Data.</strong> La disponibilidad de grandes volúmenes de datos y poder de cómputo impulsa modelos más potentes.</p>
        </div>
        <div class="tl-item">
          <div class="tl-dot"></div>
          <div class="tl-year">Años 2020+</div>
          <p class="tl-text"><strong>IA generativa.</strong> Modelos que crean texto, imágenes, audio y video nuevos, transformando la comunicación y el diseño.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ No todo es IA ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Clarificación</span>
      <h2 class="section-title">No todo es IA</h2>
      <p class="section-subtitle">Conocer la diferencia evita expectativas irreales y permite elegir la herramienta adecuada.</p>
      <div class="comp-grid">
        <div class="glass comp-card">
          <div class="comp-icon">🧠</div>
          <h3>Inteligencia Artificial</h3>
          <p>Término paraguas: cualquier sistema que simule comportamientos inteligentes, desde reglas fijas hasta aprendizaje profundo.</p>
        </div>
        <div class="glass comp-card">
          <div class="comp-icon">⚙️</div>
          <h3>Automatización</h3>
          <p>Sigue reglas fijas y deterministas. No aprende ni adapta: si la entrada cambia, la regla no se ajusta sola. No siempre es IA.</p>
        </div>
        <div class="glass comp-card">
          <div class="comp-icon">📈</div>
          <h3>Machine Learning</h3>
          <p>Subcampo de la IA: el sistema aprende patrones a partir de datos y mejora su rendimiento sin ser reprogramado explícitamente.</p>
        </div>
        <div class="glass comp-card">
          <div class="comp-icon">✨</div>
          <h3>IA Generativa</h3>
          <p>Crea contenido nuevo (texto, imagen, audio, video) a partir de patrones aprendidos. Es un tipo especial de ML.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Aplicaciones ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Aplicaciones</span>
      <h2 class="section-title">Aplicaciones de la IA en comunicación y diseño</h2>
      <p class="section-subtitle">Nueve formas en que la IA ya está presente en el trabajo cotidiano.</p>
      <div class="app-grid">
        <div class="glass app-card">
          <span class="app-icon">🖼️</span>
          <h3>Generación y edición de imágenes</h3>
          <p>Creación de visuales desde descripciones textuales o modificación inteligente de fotos existentes.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">✍️</span>
          <h3>Redacción de textos</h3>
          <p>Borradores, titulares, resúmenes y variaciones de copy generados en segundos.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">📊</span>
          <h3>Análisis de datos</h3>
          <p>Detección de patrones y tendencias en grandes volúmenes de información de campañas.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">🏷️</span>
          <h3>Clasificación de contenidos</h3>
          <p>Etiquetado automático de artículos, posts y multimedia por tema o sentimiento.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">🎯</span>
          <h3>Personalización de campañas</h3>
          <p>Adaptación de mensajes y creatividades a segmentos de audiencia específicos.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">📝</span>
          <h3>Transcripción</h3>
          <p>Conversión de audio a texto con alta precisión, útil para entrevistas y reuniones.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">🗣️</span>
          <h3>Síntesis de voz</h3>
          <p>Generación de locuciones naturales para videos, pódcasts y asistentes de voz.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">🤖</span>
          <h3>Atención automatizada</h3>
          <p>Chatbots que responden consultas frecuentes y escalan la atención 24/7.</p>
        </div>
        <div class="glass app-card">
          <span class="app-icon">👥</span>
          <h3>Análisis de audiencias</h3>
          <p>Comprensión de comportamientos, intereses y sentimientos del público objetivo.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Categorías de herramientas ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Herramientas</span>
      <h2 class="section-title">Categorías de herramientas de IA</h2>
      <p class="section-subtitle">Cada categoría apoya tareas distintas. Conocerlas ayuda a elegir con criterio.</p>
      <div class="tool-grid">
        <div class="glass tool-card">
          <h3>📝 Generación de contenido de texto</h3>
          <p class="task">Crea borradores, resúmenes, titulares y variaciones de copy.</p>
          <p class="example"><strong>Ejemplo:</strong> Redactar múltiples versiones de un copy para A/B testing en anuncios digitales.</p>
        </div>
        <div class="glass tool-card">
          <h3>🖼️ Generación de imagen</h3>
          <p class="task">Produce visuales, ilustraciones y fotomontajes desde prompts.</p>
          <p class="example"><strong>Ejemplo:</strong> Generar concepts visuales rápidos para un pitch de marca.</p>
        </div>
        <div class="glass tool-card">
          <h3>🎵 Generación de audio</h3>
          <p class="task">Sintetiza voz, música y efectos sonoros.</p>
          <p class="example"><strong>Ejemplo:</strong> Crear una locución provisional para un spot antes de grabar con talento real.</p>
        </div>
        <div class="glass tool-card">
          <h3>🎬 Generación de video</h3>
          <p class="task">Edita, compone o genera clips de video automáticamente.</p>
          <p class="example"><strong>Ejemplo:</strong> Producir un video resumen de evento a partir de fotos y un guion breve.</p>
        </div>
        <div class="glass tool-card">
          <h3>💬 Asistentes conversacionales</h3>
          <p class="task">Interactúa en lenguaje natural para responder consultas o guiar tareas.</p>
          <p class="example"><strong>Ejemplo:</strong> Un chatbot que orienta a un cliente paso a paso para configurar su cuenta.</p>
        </div>
        <div class="glass tool-card">
          <h3>📈 Analítica de datos</h3>
          <p class="task">Detecta patrones, segmenta audiencias y predice resultados.</p>
          <p class="example"><strong>Ejemplo:</strong> Clasificación de comentarios por sentimiento para detectar reputación en crisis.</p>
        </div>
        <div class="glass tool-card">
          <h3>⚡ Automatización</h3>
          <p class="task">Ejecuta flujos repetitivos sin intervención humana continua.</p>
          <p class="example"><strong>Ejemplo:</strong> Publicar automáticamente en redes cuando un artículo es aprobado en el CMS.</p>
        </div>
        <div class="glass tool-card">
          <h3>♿ Accesibilidad</h3>
          <p class="task">Adapta contenido a formatos equivalentes para personas con discapacidad.</p>
          <p class="example"><strong>Ejemplo:</strong> Transcripción y subtitulado automático de videos para personas sordas o con baja audición.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Analítica y audiencias ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Datos</span>
      <h2 class="section-title">Analítica de datos y seguimiento de audiencias</h2>
      <p class="section-subtitle">Lo que se mide y cómo se transforma en decisiones de comunicación.</p>
      <div class="glass-strong" style="padding:36px 32px;">
        <p style="font-size:.95rem; color:rgba(224,224,240,.75); margin-bottom:20px;"><strong style="color:#7f5af0;-webkit-text-fill-color:#7f5af0;">¿Qué se mide?</strong></p>
        <div class="metrics-row">
          <span class="metric-tag">Intentos de interacción</span>
          <span class="metric-tag">Tiempos de resolución</span>
          <span class="metric-tag">Interacciones por usuario</span>
          <span class="metric-tag">Alcance e impresiones</span>
          <span class="metric-tag">Tasa de conversión</span>
          <span class="metric-tag">Sentimiento de comentarios</span>
        </div>
        <p style="font-size:.93rem; color:rgba(224,224,240,.68); margin-bottom:12px;">Estos indicadores permiten <strong style="color:#e0e0f0;-webkit-text-fill-color:#e0e0f0;">identificar qué contenidos resonan</strong>, optimizar recorridos de usuario, ajustar mensajes y asignar presupuesto a las tácticas más efectivas.</p>
        <div class="privacy-note">
          <strong>⚠️ Nota sobre privacidad</strong>
          <p>Todos los datos de audiencia deben ser <strong>anonimizados</strong> y tratados conforme a la normativa vigente (GDPR, leyes locales). No se rastrea identidad personal sin consentimiento informado. La ética no es opcional.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Riesgos éticos ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Ética</span>
      <h2 class="section-title">Riesgos éticos del uso de IA</h2>
      <p class="section-subtitle">Cada riesgo viene con una recomendación concreta de uso responsable.</p>
      <div class="risk-grid">
        <div class="glass risk-card">
          <h3>⚠️ Sesgos</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">Los modelos reproducen prejuicios presentes en los datos de entrenamiento.</p>
          <p class="rec"><strong>Recomendación:</strong> Auditar salidas del modelo con muestras diversas y corregir sistemáticamente.</p>
        </div>
        <div class="glass risk-card">
          <h3>🔒 Privacidad</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">Datos personales pueden filtrarse en prompts o resultados.</p>
          <p class="rec"><strong>Recomendación:</strong> No ingresar datos sensibles y anonimizar toda información antes de procesarla.</p>
        </div>
        <div class="glass risk-card">
          <h3>©️ Copyright</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">Contenido generado puede infringir derechos de autor existentes.</p>
          <p class="rec"><strong>Recomendación:</strong> Verificar originalidad y atribuir fuentes; no publicar sin revisión humana.</p>
        </div>
        <div class="glass risk-card">
          <h3>❌ Errores (alucinaciones)</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">La IA puede generar información plausible pero falsa.</p>
          <p class="rec"><strong>Recomendación:</strong> Siempre verificar hechos con fuentes primarias antes de distribuir.</p>
        </div>
        <div class="glass risk-card">
          <h3>🔗 Dependencia</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">Delegar sin criterio erosiona el pensamiento crítico y la autonomía profesional.</p>
          <p class="rec"><strong>Recomendación:</strong> Usar la IA como asistente, no como sustituto; mantener juicio experto.</p>
        </div>
        <div class="glass risk-card">
          <h3>🌀 Desinformación</h3>
          <p style="font-size:.88rem;color:rgba(224,224,240,.65);">Contenido sintético puede alimentar campañas de manipulación a escala.</p>
          <p class="rec"><strong>Recomendación:</strong> Marcar contenido generado como tal y difundir solo verificado.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Automatización y chatbots ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Chatbots</span>
      <h2 class="section-title">Automatización y asistentes conversacionales</h2>
      <p class="chat-intro">Un <strong>chatbot</strong> es un programa que simula una conversación en lenguaje natural para guiar al usuario paso a paso en tareas como resolver dudas, completar formularios o configurar servicios. Su calidad depende tanto del diseño conversacional como del modelo subyacente.</p>
      <div class="practice-grid">
        <div class="glass-strong practice-block good">
          <h3>✅ Buenas prácticas</h3>
          <ul>
            <li>Aceptar variantes de formato (p. ej. «0 4 2», «042», «cero cuatro dos»)</li>
            <li>Dar retroalimentación precisa y honesta sobre el estado del proceso</li>
            <li>Mantener supervisión humana para casos complejos o sensibles</li>
            <li>Ofrecer escalamiento a persona real cuando el usuario lo solicite</li>
            <li>Registrar interacciones para mejorar continuamente el flujo</li>
          </ul>
        </div>
        <div class="glass-strong practice-block bad">
          <h3>🚫 Señales de alerta</h3>
          <ul>
            <li>Rigidez que frustra: rechazar cualquier entrada fuera del formato esperado</li>
            <li>Falsa seguridad del tipo «¡Casi!» cuando el error es del sistema</li>
            <li>Pistas automáticas falsas que confunden más que ayudan</li>
            <li>Tonos de voz que apuran o presionan al usuario</li>
            <li>Ocultar que se habla con un bot y no con una persona</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Accesibilidad ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Inclusión</span>
      <h2 class="section-title">Accesibilidad, transcripciones y subtítulos</h2>
      <div class="glass-strong" style="padding:36px 32px;">
        <ul class="acc-list">
          <li><strong style="color:#e0e0f0;-webkit-text-fill-color:#e0e0f0;">Adaptar contenido a varios formatos equivalentes</strong> — texto, audio, imagen, video— sin perder la esencia del desafío ni la riqueza informativa.</li>
          <li><strong style="color:#e0e0f0;-webkit-text-fill-color:#e0e0f0;">Describir matices</strong> — ritmo, pausas, énfasis, expresión— para que la transcripción no sea solo texto plano sino una representación fiel del mensaje oral.</li>
          <li><strong style="color:#e0e0f0;-webkit-text-fill-color:#e0e0f0;">Evitar la saturación textual</strong> — un muro de texto puede ser tan excluyente como la falta de subtítulos; segmentar, jerarquizar y acompañar con visuales.</li>
          <li><strong style="color:#e0e0f0;-webkit-text-fill-color:#e0e0f0;">Subtitulado preciso</strong> — incluir identificación de hablantes, efectos sonoros relevantes y marcas de énfasis, no solo las palabras.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- ═══════ Principios UNESCO ═══════ -->
  <section>
    <div class="container">
      <span class="section-label">Marco ético</span>
      <h2 class="section-title">Principios éticos UNESCO para la IA</h2>
      <p class="section-subtitle">Cuatro pilares que deben guiar todo despliegue de inteligencia artificial.</p>
      <div class="unesco-grid">
        <div class="glass unesco-card">
          <span class="icon">🔍</span>
          <h3>Transparencia</h3>
          <p>Explicar cómo funcionan los sistemas y qué datos utilizan.</p>
        </div>
        <div class="glass unesco-card">
          <span class="icon">⚖️</span>
          <h3>Equidad</h3>
          <p>Garantizar resultados justos y no discriminatorios para todos los grupos.</p>
        </div>
        <div class="glass unesco-card">
          <span class="icon">🛡️</span>
          <h3>Protección de la privacidad</h3>
          <p>Resguardar los datos personales y el consentimiento informado.</p>
        </div>
        <div class="glass unesco-card">
          <span class="icon">🌿</span>
          <h3>Sostenibilidad</h3>
          <p>Minimizar el impacto ambiental y social del cómputo intensivo.</p>
        </div>
        <div class="glass unesco-card">
          <span class="icon">🧑‍⚖️</span>
          <h3>Supervisión humana</h3>
          <p>Mantener la capacidad de decisión y corrección en manos de personas.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ═══════ Reflexión ═══════ -->
  <section>
    <div class="container">
      <div class="glass-strong reflect-card">
        <span class="section-label" style="margin-bottom:20px;">Reflexión final</span>
        <blockquote>
          «La IA no reemplaza al comunicador: <em>amplifica</em> su alcance. El reto es usarla con <em>criterio crítico</em>, <em>creatividad intencionada</em> y <em>responsabilidad ética</em> —para que la tecnología sirva a las personas, no al revés.»
        </blockquote>
      </div>
    </div>
  </section>

  <!-- ═══════ FOOTER ═══════ -->
  <footer>
    <p><strong>Carlos Yamir Espinoza Alfaro</strong> — IA+Data 2026</p>
  </footer>

</body>
</html>
