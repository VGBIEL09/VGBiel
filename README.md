<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VGBiel — Canal do YouTube</title>
  <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;400;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #080c10;
      --surface: #0d1318;
      --card: #111820;
      --border: #1e2d3d;
      --accent: #00c8ff;
      --accent2: #ff4d00;
      --text: #d6e8f5;
      --muted: #5a7a90;
      --glow: 0 0 24px rgba(0,200,255,0.25);
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--bg);
      color: var(--text);
      font-family: 'Rajdhani', sans-serif;
      font-size: 17px;
      line-height: 1.6;
      overflow-x: hidden;
    }
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(0,200,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(0,200,255,0.03) 1px, transparent 1px);
      background-size: 60px 60px;
      pointer-events: none;
      z-index: 0;
    }
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 48px;
      background: rgba(8,12,16,0.9);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }
    .nav-logo {
      font-family: 'Orbitron', sans-serif;
      font-weight: 900;
      font-size: 1.3rem;
      color: var(--accent);
      letter-spacing: 0.08em;
      text-decoration: none;
      text-shadow: var(--glow);
    }
    .nav-links { display: flex; gap: 36px; list-style: none; }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--accent); }
    .nav-cta {
      background: var(--accent);
      color: #000 !important;
      padding: 8px 22px;
      border-radius: 2px;
      font-weight: 700 !important;
      clip-path: polygon(0 0, calc(100% - 8px) 0, 100% 8px, 100% 100%, 8px 100%, 0 calc(100% - 8px));
      transition: box-shadow 0.2s !important;
    }
    .nav-cta:hover { box-shadow: 0 0 20px rgba(0,200,255,0.5) !important; }
    .hero {
      position: relative;
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      padding: 120px 24px 80px;
      z-index: 1;
    }
    .hero-glow {
      position: absolute;
      width: 600px; height: 600px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(0,200,255,0.1) 0%, transparent 70%);
      top: 50%; left: 50%;
      transform: translate(-50%, -50%);
      animation: pulse 4s ease-in-out infinite;
    }
    @keyframes pulse {
      0%, 100% { transform: translate(-50%, -50%) scale(1); opacity: 1; }
      50% { transform: translate(-50%, -50%) scale(1.15); opacity: 0.6; }
    }
    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(24px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .hero-tag {
      display: inline-block;
      font-family: 'Orbitron', sans-serif;
      font-size: 0.7rem;
      font-weight: 700;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--accent);
      border: 1px solid var(--accent);
      padding: 6px 16px;
      margin-bottom: 28px;
      animation: fadeUp 0.6s ease both;
    }
    .hero h1 {
      font-family: 'Orbitron', sans-serif;
      font-weight: 900;
      font-size: clamp(3rem, 9vw, 7rem);
      line-height: 0.95;
      letter-spacing: -0.02em;
      text-transform: uppercase;
      animation: fadeUp 0.7s 0.1s ease both;
    }
    .hero h1 .accent { color: var(--accent); text-shadow: var(--glow); }
    .hero-desc {
      max-width: 520px;
      margin: 28px auto 0;
      color: var(--muted);
      font-size: 1.05rem;
      animation: fadeUp 0.7s 0.2s ease both;
    }
    .hero-buttons {
      display: flex;
      gap: 16px;
      justify-content: center;
      margin-top: 44px;
      flex-wrap: wrap;
      animation: fadeUp 0.7s 0.3s ease both;
    }
    .btn-primary {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: var(--accent);
      color: #000;
      font-family: 'Orbitron', sans-serif;
      font-weight: 700;
      font-size: 0.8rem;
      letter-spacing: 0.1em;
      padding: 14px 32px;
      text-decoration: none;
      clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 10px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
      transition: box-shadow 0.2s, transform 0.2s;
    }
    .btn-primary:hover { box-shadow: 0 0 32px rgba(0,200,255,0.5); transform: translateY(-2px); }
    .btn-secondary {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      border: 1px solid var(--border);
      color: var(--text);
      font-family: 'Orbitron', sans-serif;
      font-weight: 700;
      font-size: 0.8rem;
      letter-spacing: 0.1em;
      padding: 14px 32px;
      text-decoration: none;
      background: rgba(255,255,255,0.03);
      clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 10px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
      transition: border-color 0.2s, color 0.2s;
    }
    .btn-secondary:hover { border-color: var(--accent); color: var(--accent); }
    .stats-bar {
      display: flex;
      justify-content: center;
      margin-top: 72px;
      flex-wrap: wrap;
      animation: fadeUp 0.7s 0.4s ease both;
    }
    .stat {
      padding: 20px 40px;
      border: 1px solid var(--border);
      border-right: none;
      background: rgba(13,19,24,0.8);
      text-align: center;
    }
    .stat:last-child { border-right: 1px solid var(--border); }
    .stat-value {
      font-family: 'Orbitron', sans-serif;
      font-size: 1.6rem;
      font-weight: 900;
      color: var(--accent);
      display: block;
    }
    .stat-label {
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--muted);
    }
    .divider {
      width: 100%;
      height: 1px;
      background: linear-gradient(90deg, transparent, var(--border), transparent);
    }
    section {
      position: relative;
      z-index: 1;
      padding: 100px 48px;
      max-width: 1200px;
      margin: 0 auto;
    }
    .section-label {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.65rem;
      font-weight: 700;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 16px;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    .section-label::before {
      content: '';
      display: block;
      width: 32px;
      height: 1px;
      background: var(--accent);
    }
    h2 {
      font-family: 'Orbitron', sans-serif;
      font-weight: 900;
      font-size: clamp(1.8rem, 4vw, 2.8rem);
      letter-spacing: -0.01em;
      text-transform: uppercase;
      line-height: 1.1;
      margin-bottom: 48px;
    }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 48px;
      align-items: center;
    }
    .about-text p { color: var(--muted); margin-bottom: 16px; font-size: 1.05rem; }
    .about-text p strong { color: var(--text); }
    .about-tags { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; }
    .tag {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.65rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 6px 14px;
      border: 1px solid var(--border);
      color: var(--muted);
      transition: border-color 0.2s, color 0.2s;
    }
    .tag.active { border-color: var(--accent); color: var(--accent); background: rgba(0,200,255,0.07); }
    .about-visual { display: flex; align-items: center; justify-content: center; }
    .avatar-frame {
      width: 260px;
      height: 260px;
      border: 1px solid var(--accent);
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      background: var(--card);
      clip-path: polygon(0 0, calc(100% - 20px) 0, 100% 20px, 100% 100%, 20px 100%, 0 calc(100% - 20px));
      box-shadow: var(--glow);
    }
    .avatar-icon { font-size: 5rem; }
    .content-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 2px;
    }
    .content-card {
      background: var(--card);
      border: 1px solid var(--border);
      padding: 32px 28px;
      position: relative;
      overflow: hidden;
      transition: border-color 0.3s, transform 0.3s;
    }
    .content-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 2px;
      background: linear-gradient(90deg, var(--accent), transparent);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.3s;
    }
    .content-card:hover { border-color: rgba(0,200,255,0.3); transform: translateY(-4px); }
    .content-card:hover::before { transform: scaleX(1); }
    .card-icon { font-size: 2rem; margin-bottom: 18px; display: block; }
    .card-title {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.85rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 10px;
    }
    .card-desc { color: var(--muted); font-size: 0.95rem; }
    .card-num {
      position: absolute;
      bottom: 20px; right: 20px;
      font-family: 'Orbitron', sans-serif;
      font-size: 2.5rem;
      font-weight: 900;
      color: rgba(255,255,255,0.03);
    }
    .videos-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
    }
    .video-card {
      border: 1px solid var(--border);
      background: var(--card);
      overflow: hidden;
      text-decoration: none;
      display: block;
      transition: border-color 0.3s, transform 0.3s;
    }
    .video-card:hover { border-color: rgba(0,200,255,0.4); transform: translateY(-4px); }
    .video-thumb {
      aspect-ratio: 16/9;
      background: linear-gradient(135deg, #0a1520 0%, #0d2030 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      position: relative;
    }
    .video-thumb-icon { font-size: 2.5rem; }
    .video-play {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(0,200,255,0.08);
      opacity: 0;
      transition: opacity 0.3s;
    }
    .video-card:hover .video-play { opacity: 1; }
    .play-btn {
      width: 52px; height: 52px;
      background: var(--accent);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 1.2rem;
      color: #000;
      font-weight: 700;
    }
    .video-info { padding: 18px 20px; }
    .video-label {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.6rem;
      font-weight: 700;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 8px;
    }
    .video-title { color: var(--text); font-weight: 600; font-size: 0.95rem; line-height: 1.4; margin-bottom: 10px; }
    .video-meta { display: flex; justify-content: space-between; font-size: 0.8rem; color: var(--muted); }
    .cta-section {
      text-align: center;
      padding: 120px 48px;
      position: relative;
      z-index: 1;
    }
    .cta-box {
      max-width: 700px;
      margin: 0 auto;
      border: 1px solid var(--border);
      background: var(--card);
      padding: 72px 56px;
      position: relative;
      clip-path: polygon(0 0, calc(100% - 24px) 0, 100% 24px, 100% 100%, 24px 100%, 0 calc(100% - 24px));
    }
    .cta-box::before {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(ellipse at center, rgba(0,200,255,0.06) 0%, transparent 70%);
      pointer-events: none;
    }
    .cta-box h2 { margin-bottom: 16px; }
    .cta-box p { color: var(--muted); max-width: 400px; margin: 0 auto 40px; }
    footer {
      position: relative;
      z-index: 1;
      border-top: 1px solid var(--border);
      padding: 32px 48px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: rgba(8,12,16,0.9);
    }
    .footer-logo {
      font-family: 'Orbitron', sans-serif;
      font-weight: 900;
      font-size: 1rem;
      color: var(--accent);
      letter-spacing: 0.08em;
    }
    .footer-copy { font-size: 0.8rem; color: var(--muted); }
    .footer-links { display: flex; gap: 24px; }
    .footer-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.85rem;
      font-weight: 600;
      transition: color 0.2s;
    }
    .footer-links a:hover { color: var(--accent); }
    @keyframes scanline {
      0% { top: -5%; }
      100% { top: 105%; }
    }
    .scanline {
      position: fixed;
      left: 0; right: 0;
      height: 3px;
      background: linear-gradient(transparent, rgba(0,200,255,0.05), transparent);
      animation: scanline 8s linear infinite;
      pointer-events: none;
      z-index: 200;
    }
    @media (max-width: 768px) {
      nav { padding: 16px 20px; }
      .nav-links { display: none; }
      section { padding: 70px 20px; }
      .about-grid { grid-template-columns: 1fr; }
      .about-visual { order: -1; }
      .content-grid { grid-template-columns: 1fr; }
      .videos-grid { grid-template-columns: 1fr; }
      .stat { padding: 14px 22px; }
      footer { flex-direction: column; gap: 16px; text-align: center; }
      .cta-box { padding: 40px 24px; }
    }
  </style>
</head>
<body>
  <div class="scanline"></div>
  <nav>
    <a href="#" class="nav-logo">VGBiel</a>
    <ul class="nav-links">
      <li><a href="#sobre">Sobre</a></li>
      <li><a href="#conteudo">Conteudo</a></li>
      <li><a href="#videos">Videos</a></li>
      <li><a href="https://youtube.com/@vgbiel" target="_blank" class="nav-cta">Inscrever-se</a></li>
    </ul>
  </nav>

  <div class="hero">
    <div class="hero-glow"></div>
    <div>
      <div class="hero-tag">Canal do YouTube</div>
      <h1><span class="accent">VG</span>Biel</h1>
      <p class="hero-desc">Minecraft Bedrock, Addons, Scripts e muito mais. Conteudo criado por quem realmente entende do game.</p>
      <div class="hero-buttons">
        <a href="https://youtube.com/@vgbiel" target="_blank" class="btn-primary">Ver Canal</a>
        <a href="#sobre" class="btn-secondary">Saiba Mais</a>
      </div>
      <div class="stats-bar">
        <div class="stat"><span class="stat-value">🎮</span><span class="stat-label">Minecraft</span></div>
        <div class="stat"><span class="stat-value">📦</span><span class="stat-label">Addons</span></div>
        <div class="stat"><span class="stat-value">⚡</span><span class="stat-label">Script API</span></div>
        <div class="stat"><span class="stat-value">🇧🇷</span><span class="stat-label">Portugues</span></div>
      </div>
    </div>
  </div>

  <div class="divider"></div>

  <section id="sobre">
    <div class="section-label">Quem sou eu</div>
    <div class="about-grid">
      <div class="about-text">
        <h2>Criador de<br /><span style="color:var(--accent)">Addons</span> &<br />Conteudo</h2>
        <p>Sou o <strong>VGBiel</strong>, criador brasileiro apaixonado por <strong>Minecraft Bedrock Edition</strong>. Desenvolvo addons complexos, scripts com a Script API e conteudo que une tecnologia com diversao.</p>
        <p>Meus projetos incluem addons de <strong>cross-compatibilidade</strong> entre mods, sistemas de economia, moedas, lojas e muito mais — tudo feito na mao, com muito JavaScript e amor ao jogo.</p>
        <div class="about-tags">
          <span class="tag active">Minecraft Bedrock</span>
          <span class="tag active">Behavior Packs</span>
          <span class="tag active">Resource Packs</span>
          <span class="tag active">Script API</span>
          <span class="tag">JavaScript</span>
          <span class="tag">Addon Dev</span>
        </div>
      </div>
      <div class="about-visual">
        <div class="avatar-frame">
          <span class="avatar-icon">⛏️</span>
        </div>
      </div>
    </div>
  </section>

  <div class="divider"></div>

  <section id="conteudo">
    <div class="section-label">O que voce vai encontrar</div>
    <h2>Tipos de<br /><span style="color:var(--accent)">Conteudo</span></h2>
    <div class="content-grid">
      <div class="content-card">
        <span class="card-icon">📦</span>
        <div class="card-title">Addons Originais</div>
        <div class="card-desc">Addons desenvolvidos do zero para Minecraft Bedrock, incluindo sistemas completos como economia, lojas e itens personalizados.</div>
        <span class="card-num">01</span>
      </div>
      <div class="content-card">
        <span class="card-icon">🔗</span>
        <div class="card-title">Cross-Compatibilidade</div>
        <div class="card-desc">Projetos que unem multiplos addons — Botania, Eidolon, SkilledIte, Bees+ — em uma unica experiencia coesa e integrada.</div>
        <span class="card-num">02</span>
      </div>
      <div class="content-card">
        <span class="card-icon">⚡</span>
        <div class="card-title">Script API e JS</div>
        <div class="card-desc">Explorando o poder da Script API do Bedrock com JavaScript para criar mecanicas avancadas e sistemas dinamicos no jogo.</div>
        <span class="card-num">03</span>
      </div>
      <div class="content-card">
        <span class="card-icon">🏦</span>
        <div class="card-title">Sistemas Complexos</div>
        <div class="card-desc">Implementacoes como o Lightman's Currency — Coin Mint, ATM, Item Trader e banco via scoreboard — recriados no Bedrock.</div>
        <span class="card-num">04</span>
      </div>
      <div class="content-card">
        <span class="card-icon">🎨</span>
        <div class="card-title">Texturas e Design</div>
        <div class="card-desc">Criacao de paletas de cores extraidas de texturas de itens, aplicadas em recursos visuais coerentes e estilizados.</div>
        <span class="card-num">05</span>
      </div>
      <div class="content-card">
        <span class="card-icon">📚</span>
        <div class="card-title">Tutoriais e Guias</div>
        <div class="card-desc">Conteudo educativo sobre desenvolvimento de addons, JavaScript e a API do Bedrock, tudo em portugues e de forma acessivel.</div>
        <span class="card-num">06</span>
      </div>
    </div>
  </section>

  <div class="divider"></div>

  <section id="videos">
    <div class="section-label">Confira o canal</div>
    <h2>Projetos em<br /><span style="color:var(--accent)">Destaque</span></h2>
    <div class="videos-grid">
      <a href="https://youtube.com/@vgbiel" target="_blank" class="video-card">
        <div class="video-thumb">
          <span class="video-thumb-icon">🏦</span>
          <div class="video-play"><div class="play-btn">▶</div></div>
        </div>
        <div class="video-info">
          <div class="video-label">Addon</div>
          <div class="video-title">Lightman's Currency no Bedrock — Sistema de Moedas Completo</div>
          <div class="video-meta"><span>Minecraft Bedrock</span><span>Script API</span></div>
        </div>
      </a>
      <a href="https://youtube.com/@vgbiel" target="_blank" class="video-card">
        <div class="video-thumb">
          <span class="video-thumb-icon">🌸</span>
          <div class="video-play"><div class="play-btn">▶</div></div>
        </div>
        <div class="video-info">
          <div class="video-thumb">
          <span class="video-thumb-icon">🐝</span>
          <div class="video-play"><div class="play-btn">▶</div></div>
        </div>
        <div class="video-info">
          <div class="video-label">Cross-Compat</div>
          <div class="video-title">Bees+ Addon — Integracao Total com o Ecossistema de Addons</div>
          <div class="video-meta"><span>Resource Pack</span><span>Bedrock</span></div>
        </div>
      </a>
    </div>
  </section>

  <div class="cta-section">
    <div class="cta-box">
      <div class="section-label" style="justify-content:center;margin-bottom:20px;">Junte-se a comunidade</div>
      <h2>Inscreva-se no<br /><span style="color:var(--accent)">Canal</span></h2>
      <p>Fique por dentro de todos os projetos, addons e tutoriais. Conteudo novo toda semana.</p>
      <a href="https://youtube.com/@vgbiel" target="_blank" class="btn-primary">Ver Canal no YouTube</a>
    </div>
  </div>

  <footer>
    <div class="footer-logo">VGBiel</div>
    <div class="footer-copy">2025 VGBiel · Todos os direitos reservados</div>
    <div class="footer-links">
      <a href="https://youtube.com/@vgbiel" target="_blank">YouTube</a>
    </div>
  </footer>
</body>
</html>
