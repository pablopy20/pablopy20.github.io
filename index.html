<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vip Hotel — David Canabarro</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=Montserrat:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #C9A96E;
    --gold-light: #E8D5A3;
    --gold-dark: #8B6914;
    --dark: #0E0E0E;
    --dark2: #1A1A1A;
    --dark3: #242424;
    --dark4: #2E2E2E;
    --cream: #F5F0E8;
    --text-muted: #888;
    --text-light: #CCC;
  }
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  body { background: var(--dark); color: var(--cream); font-family: 'Montserrat', sans-serif; font-weight: 300; overflow-x: hidden; cursor: none; }

  .cursor { width: 8px; height: 8px; background: var(--gold); border-radius: 50%; position: fixed; pointer-events: none; z-index: 9999; transition: transform 0.15s ease; transform: translate(-50%,-50%); }
  .cursor-ring { width: 36px; height: 36px; border: 1px solid var(--gold); border-radius: 50%; position: fixed; pointer-events: none; z-index: 9998; transition: transform 0.4s ease, width 0.3s, height 0.3s, opacity 0.3s; transform: translate(-50%,-50%); opacity: 0.5; }

  nav { position: fixed; top: 0; left: 0; right: 0; z-index: 100; padding: 28px 60px; display: flex; align-items: center; justify-content: space-between; background: linear-gradient(to bottom, rgba(14,14,14,0.95), transparent); transition: background 0.4s, padding 0.4s; }
  nav.scrolled { background: rgba(14,14,14,0.97); padding: 18px 60px; border-bottom: 1px solid rgba(201,169,110,0.15); }
  .logo { font-family: 'Cormorant Garamond', serif; font-size: 26px; font-weight: 300; letter-spacing: 4px; color: var(--gold); text-decoration: none; }
  .logo span { color: var(--cream); }
  .nav-links { display: flex; gap: 40px; list-style: none; }
  .nav-links a { color: var(--text-light); text-decoration: none; font-size: 11px; letter-spacing: 2.5px; text-transform: uppercase; transition: color 0.3s; }
  .nav-links a:hover { color: var(--gold); }
  .nav-cta { background: transparent; border: 1px solid var(--gold); color: var(--gold); padding: 10px 28px; font-family: 'Montserrat', sans-serif; font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase; cursor: none; transition: all 0.3s; text-decoration: none; }
  .nav-cta:hover { background: var(--gold); color: var(--dark); }

  .hero { height: 100vh; position: relative; display: flex; align-items: flex-end; padding: 0 60px 80px; overflow: hidden; }
  .hero-bg { position: absolute; inset: 0; background: linear-gradient(to right, rgba(14,14,14,0.85) 40%, rgba(14,14,14,0.3) 100%), linear-gradient(to top, rgba(14,14,14,0.9) 0%, transparent 60%), url('https://static.wixstatic.com/media/4b709b_d73cca1b958d40fa82ce8cf98aca2c65~mv2.jpg/v1/fit/w_1920,h_1040,q_90,enc_avif,quality_auto/4b709b_d73cca1b958d40fa82ce8cf98aca2c65~mv2.jpg') center/cover no-repeat; }
  .hero-content { position: relative; z-index: 2; max-width: 640px; }
  .hero-eyebrow { font-size: 10px; letter-spacing: 5px; text-transform: uppercase; color: var(--gold); margin-bottom: 20px; opacity: 0; animation: fadeUp 1s 0.3s forwards; }
  .hero-title { font-family: 'Cormorant Garamond', serif; font-size: clamp(52px,7vw,88px); font-weight: 300; line-height: 1.05; margin-bottom: 24px; opacity: 0; animation: fadeUp 1s 0.5s forwards; }
  .hero-title em { font-style: italic; color: var(--gold-light); }
  .hero-desc { font-size: 13px; line-height: 1.8; color: var(--text-light); max-width: 440px; margin-bottom: 40px; opacity: 0; animation: fadeUp 1s 0.7s forwards; }
  .hero-actions { display: flex; gap: 20px; align-items: center; opacity: 0; animation: fadeUp 1s 0.9s forwards; }
  .btn-primary { background: var(--gold); color: var(--dark); border: none; padding: 16px 40px; font-family: 'Montserrat', sans-serif; font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase; font-weight: 500; cursor: none; text-decoration: none; transition: all 0.3s; display: inline-block; }
  .btn-primary:hover { background: var(--gold-light); }
  .btn-ghost { color: var(--text-light); text-decoration: none; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; border-bottom: 1px solid rgba(255,255,255,0.2); padding-bottom: 3px; transition: all 0.3s; }
  .btn-ghost:hover { color: var(--gold); border-color: var(--gold); }

  .scroll-indicator { position: absolute; bottom: 40px; right: 60px; display: flex; flex-direction: column; align-items: center; gap: 10px; opacity: 0; animation: fadeIn 1s 1.4s forwards; }
  .scroll-indicator span { font-size: 9px; letter-spacing: 3px; text-transform: uppercase; color: var(--text-muted); writing-mode: vertical-rl; }
  .scroll-line { width: 1px; height: 60px; background: linear-gradient(to bottom, var(--gold), transparent); animation: scrollLine 2s 1.4s infinite; }

  .gold-divider { display: flex; align-items: center; gap: 20px; margin: 0 auto 48px; max-width: 200px; }
  .gold-divider::before, .gold-divider::after { content: ''; flex: 1; height: 1px; background: var(--gold); opacity: 0.4; }
  .gold-divider-diamond { width: 6px; height: 6px; background: var(--gold); transform: rotate(45deg); flex-shrink: 0; }
  .gold-line { width: 48px; height: 1px; background: var(--gold); margin: 0 auto 48px; opacity: 0.6; }

  section { padding: 100px 60px; }
  .section-eyebrow { font-size: 10px; letter-spacing: 5px; text-transform: uppercase; color: var(--gold); text-align: center; margin-bottom: 16px; }
  .section-title { font-family: 'Cormorant Garamond', serif; font-size: clamp(36px,4vw,56px); font-weight: 300; text-align: center; margin-bottom: 16px; line-height: 1.15; }
  .section-title em { font-style: italic; color: var(--gold-light); }
  .section-sub { text-align: center; font-size: 13px; color: var(--text-muted); line-height: 1.8; max-width: 500px; margin: 0 auto 64px; }

  .about { background: var(--dark2); display: grid; grid-template-columns: 1fr 1fr; gap: 0; padding: 0; overflow: hidden; }
  .about-img { height: 600px; background: url('https://static.wixstatic.com/media/4b709b_d8209992bb2e48fa9c56b57a9d4e7b2c~mv2.jpg/v1/fit/w_1920,h_1040,q_90,enc_avif,quality_auto/4b709b_d8209992bb2e48fa9c56b57a9d4e7b2c~mv2.jpg') center/cover; position: relative; }
  .about-img::after { content: ''; position: absolute; inset: 0; background: rgba(201,169,110,0.05); }
  .about-content { padding: 80px 70px; display: flex; flex-direction: column; justify-content: center; }
  .about-content .section-eyebrow, .about-content .section-title { text-align: left; }
  .about-content .section-title { margin-bottom: 24px; }
  .about-text { font-size: 13px; line-height: 1.9; color: var(--text-light); margin-bottom: 16px; }
  .about-stats { display: grid; grid-template-columns: repeat(3,1fr); gap: 24px; margin-top: 48px; padding-top: 40px; border-top: 1px solid rgba(201,169,110,0.2); }
  .stat-number { font-family: 'Cormorant Garamond', serif; font-size: 44px; font-weight: 300; color: var(--gold); line-height: 1; margin-bottom: 6px; }
  .stat-label { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-muted); }

  .quartos { background: var(--dark); }
  .quartos-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 2px; }
  .quarto-card { position: relative; height: 520px; overflow: hidden; cursor: none; }
  .quarto-bg { width: 100%; height: 100%; background-size: cover; background-position: center; transition: transform 0.8s ease; }
  .quarto-card:hover .quarto-bg { transform: scale(1.06); }
  .quarto-overlay { position: absolute; inset: 0; background: linear-gradient(to top, rgba(14,14,14,0.95) 0%, rgba(14,14,14,0.2) 60%, transparent 100%); transition: background 0.4s; }
  .quarto-card:hover .quarto-overlay { background: linear-gradient(to top, rgba(14,14,14,0.98) 0%, rgba(14,14,14,0.5) 60%, rgba(14,14,14,0.1) 100%); }
  .quarto-content { position: absolute; bottom: 0; left: 0; right: 0; padding: 40px; transform: translateY(20px); transition: transform 0.4s ease; }
  .quarto-card:hover .quarto-content { transform: translateY(0); }
  .quarto-tag { font-size: 9px; letter-spacing: 3px; text-transform: uppercase; color: var(--gold); margin-bottom: 10px; }
  .quarto-name { font-family: 'Cormorant Garamond', serif; font-size: 32px; font-weight: 300; margin-bottom: 14px; }
  .quarto-desc { font-size: 12px; line-height: 1.7; color: var(--text-light); margin-bottom: 20px; max-height: 0; overflow: hidden; transition: max-height 0.4s ease; }
  .quarto-card:hover .quarto-desc { max-height: 80px; }
  .quarto-amenities { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 20px; }
  .amenity-tag { font-size: 9px; letter-spacing: 1.5px; text-transform: uppercase; color: var(--gold); border: 1px solid rgba(201,169,110,0.3); padding: 4px 10px; }
  .quarto-cta { display: inline-block; font-size: 10px; letter-spacing: 2.5px; text-transform: uppercase; color: var(--gold); text-decoration: none; border-bottom: 1px solid var(--gold); padding-bottom: 2px; opacity: 0; transition: opacity 0.3s 0.1s; }
  .quarto-card:hover .quarto-cta { opacity: 1; }

  .comodidades { background: var(--dark2); text-align: center; }
  .comodidades-grid { display: grid; grid-template-columns: repeat(4,1fr); gap: 2px; }
  .comodidade-item { background: var(--dark3); padding: 52px 32px; transition: background 0.3s; position: relative; overflow: hidden; }
  .comodidade-item::before { content: ''; position: absolute; bottom: 0; left: 0; width: 100%; height: 2px; background: var(--gold); transform: scaleX(0); transition: transform 0.4s ease; transform-origin: left; }
  .comodidade-item:hover::before { transform: scaleX(1); }
  .comodidade-item:hover { background: var(--dark4); }
  .comodidade-icon { font-size: 32px; margin-bottom: 20px; display: block; }
  .comodidade-name { font-family: 'Cormorant Garamond', serif; font-size: 22px; font-weight: 400; margin-bottom: 10px; color: var(--cream); }
  .comodidade-desc { font-size: 11px; line-height: 1.7; color: var(--text-muted); letter-spacing: 0.5px; }

  .galeria { background: var(--dark); padding-bottom: 0; }
  .galeria-grid { display: grid; grid-template-columns: 2fr 1fr 1fr; grid-template-rows: 300px 300px; gap: 2px; margin-top: 64px; }
  .galeria-item { overflow: hidden; background-size: cover; background-position: center; transition: opacity 0.4s; cursor: none; }
  .galeria-item:hover { opacity: 0.85; }
  .galeria-item:first-child { grid-row: 1/3; }
  .galeria-item:nth-child(1) { background-image: url('https://static.wixstatic.com/media/4b709b_88e0e774a9314a82adc4a10edd552da8~mv2.jpg/v1/fit/w_1920,h_1040,q_90,enc_avif,quality_auto/4b709b_88e0e774a9314a82adc4a10edd552da8~mv2.jpg'); }
  .galeria-item:nth-child(2) { background-image: url('https://static.wixstatic.com/media/4b709b_4d13bf551e164bd9a5273a7bf196976e~mv2.jpg/v1/fill/w_1106,h_785,q_90,enc_avif,quality_auto/4b709b_4d13bf551e164bd9a5273a7bf196976e~mv2.jpg'); }
  .galeria-item:nth-child(3) { background-image: url('https://static.wixstatic.com/media/4b709b_535415dbdd914a8fb8f8aebcfc6f0d01~mv2.jpeg/v1/fit/w_960,h_785,q_90,enc_avif,quality_auto/4b709b_535415dbdd914a8fb8f8aebcfc6f0d01~mv2.jpeg'); }
  .galeria-item:nth-child(4) { background-image: url('https://static.wixstatic.com/media/4b709b_56116da20d7a47c99e82230102988bca~mv2.jpg/v1/fill/w_960,h_720,q_90,enc_avif,quality_auto/4b709b_56116da20d7a47c99e82230102988bca~mv2.jpg'); }
  .galeria-item:nth-child(5) { background-image: url('https://static.wixstatic.com/media/4b709b_1b1c0a52f2764f4d86e842b6d7d404ab~mv2.jpg/v1/fill/w_960,h_785,q_90,enc_avif,quality_auto/4b709b_1b1c0a52f2764f4d86e842b6d7d404ab~mv2.jpg'); }

  .contato { background: var(--dark2); display: grid; grid-template-columns: 1fr 1fr; gap: 0; overflow: hidden; }
  .contato-info { padding: 100px 80px; background: var(--dark3); }
  .contato-info .section-eyebrow, .contato-info .section-title { text-align: left; }
  .contato-info .section-title { margin-bottom: 48px; }
  .contato-item { display: flex; gap: 20px; margin-bottom: 36px; align-items: flex-start; }
  .contato-icon { width: 44px; height: 44px; border: 1px solid rgba(201,169,110,0.3); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
  .contato-label { font-size: 9px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-muted); margin-bottom: 6px; }
  .contato-value { font-size: 14px; color: var(--cream); line-height: 1.5; }
  .contato-value a { color: var(--cream); text-decoration: none; transition: color 0.3s; }
  .contato-value a:hover { color: var(--gold); }

  .contato-form { padding: 100px 80px; background: var(--dark2); }
  .form-title { font-family: 'Cormorant Garamond', serif; font-size: 36px; font-weight: 300; margin-bottom: 40px; }
  .form-title em { font-style: italic; color: var(--gold-light); }
  .form-group { margin-bottom: 24px; }
  .form-group label { display: block; font-size: 9px; letter-spacing: 2.5px; text-transform: uppercase; color: var(--text-muted); margin-bottom: 10px; }
  .form-group input, .form-group select, .form-group textarea { width: 100%; background: transparent; border: none; border-bottom: 1px solid rgba(201,169,110,0.25); padding: 12px 0; color: var(--cream); font-family: 'Montserrat', sans-serif; font-size: 13px; font-weight: 300; outline: none; transition: border-color 0.3s; cursor: none; -webkit-appearance: none; }
  .form-group select option { background: var(--dark2); color: var(--cream); }
  .form-group input:focus, .form-group select:focus, .form-group textarea:focus { border-color: var(--gold); }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 24px; }
  .form-submit { margin-top: 36px; width: 100%; background: var(--gold); color: var(--dark); border: none; padding: 18px; font-family: 'Montserrat', sans-serif; font-size: 10px; letter-spacing: 3px; text-transform: uppercase; font-weight: 500; cursor: none; transition: background 0.3s; }
  .form-submit:hover { background: var(--gold-light); }

  footer { background: var(--dark); padding: 60px; display: grid; grid-template-columns: 1fr auto 1fr; align-items: center; border-top: 1px solid rgba(201,169,110,0.1); }
  .footer-left { font-size: 11px; color: var(--text-muted); letter-spacing: 0.5px; line-height: 1.6; }
  .footer-logo { font-family: 'Cormorant Garamond', serif; font-size: 28px; font-weight: 300; letter-spacing: 5px; color: var(--gold); text-align: center; }
  .footer-right { display: flex; gap: 24px; justify-content: flex-end; }
  .footer-right a { font-size: 10px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-muted); text-decoration: none; transition: color 0.3s; }
  .footer-right a:hover { color: var(--gold); }

  .whatsapp-float { position: fixed; bottom: 36px; right: 36px; z-index: 200; width: 56px; height: 56px; background: #25D366; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 26px; box-shadow: 0 4px 20px rgba(37,211,102,0.3); text-decoration: none; transition: transform 0.3s, box-shadow 0.3s; cursor: none; }
  .whatsapp-float:hover { transform: scale(1.1); box-shadow: 0 6px 28px rgba(37,211,102,0.5); }

  @keyframes fadeUp { from { opacity:0; transform: translateY(30px); } to { opacity:1; transform: translateY(0); } }
  @keyframes fadeIn { from { opacity:0; } to { opacity:1; } }
  @keyframes scrollLine { 0%{transform:scaleY(0);transform-origin:top} 50%{transform:scaleY(1);transform-origin:top} 51%{transform:scaleY(1);transform-origin:bottom} 100%{transform:scaleY(0);transform-origin:bottom} }

  .reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.8s ease, transform 0.8s ease; }
  .reveal.visible { opacity: 1; transform: translateY(0); }

  .q1 { background: url('https://static.wixstatic.com/media/4b709b_4dff4f73576c4ff9b0db52bf1060593e~mv2.jpg/v1/fill/w_567,h_756,al_c,q_85,usm_0.66_1.00_0.01,enc_avif,quality_auto/6b509232-bb4b-4076-9469-b158450c569f_jfif.jpg') center/cover; }
  .q2 { background: url('https://static.wixstatic.com/media/4b709b_569bd9dcdf5a41fe96cdd67b0732dffb~mv2.jpg/v1/fill/w_567,h_753,al_c,q_85,usm_0.66_1.00_0.01,enc_avif,quality_auto/7bb0e259-99d3-48bd-8f28-7a5b2e180719_jfif.jpg') center/cover; }
  .q3 { background: url('https://static.wixstatic.com/media/4b709b_b37ad9ae6c93470eb1160dbaba17b929~mv2.jpg/v1/fill/w_567,h_756,al_c,q_85,usm_0.66_1.00_0.01,enc_avif,quality_auto/6b9a68f2-cfe0-4ecb-913b-d6bfb77b1b12_jfif.jpg') center/cover; }
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<a href="https://wa.me/5554981500770" class="whatsapp-float" target="_blank">💬</a>

<nav id="navbar">
  <a href="#" class="logo">VIP <span>HOTEL</span></a>
  <ul class="nav-links">
    <li><a href="#sobre">Sobre</a></li>
    <li><a href="#quartos">Quartos</a></li>
    <li><a href="#comodidades">Comodidades</a></li>
    <li><a href="#galeria">Galeria</a></li>
    <li><a href="#contato">Contato</a></li>
  </ul>
  <a href="https://wa.me/5554981500770" class="nav-cta" target="_blank">Reservar</a>
</nav>

<section class="hero" id="inicio">
  <div class="hero-bg"></div>
  <div class="hero-content">
    <p class="hero-eyebrow">David Canabarro · Rio Grande do Sul</p>
    <h1 class="hero-title">Uma estadia<br><em>verdadeiramente</em><br>especial</h1>
    <p class="hero-desc">Conforto, elegância e hospitalidade no coração de David Canabarro. Cada detalhe pensado para tornar sua experiência inesquecível.</p>
    <div class="hero-actions">
      <a href="https://wa.me/5554981500770" class="btn-primary" target="_blank">Faça sua reserva</a>
      <a href="#quartos" class="btn-ghost">Conhecer quartos</a>
    </div>
  </div>
  <div class="scroll-indicator">
    <div class="scroll-line"></div>
    <span>Scroll</span>
  </div>
</section>

<div class="about" id="sobre">
  <div class="about-img"></div>
  <div class="about-content">
    <p class="section-eyebrow">Sobre nós</p>
    <h2 class="section-title">Bem-vindo ao<br><em>Vip Hotel</em></h2>
    <p class="about-text">O Vip Hotel é a escolha preferida de viajantes que buscam conforto e qualidade em David Canabarro. Nossa estrutura foi projetada para oferecer uma experiência completa, combinando acomodações modernas com um atendimento caloroso e personalizado.</p>
    <p class="about-text">Localizado na Avenida Fabrício de Oliveira Pilar, 928, estamos no centro da cidade, próximos aos principais pontos comerciais e turísticos da região.</p>
    <div class="about-stats">
      <div>
        <div class="stat-number">3</div>
        <div class="stat-label">Tipos de quarto</div>
      </div>
      <div>
        <div class="stat-number">4+</div>
        <div class="stat-label">Comodidades</div>
      </div>
      <div>
        <div class="stat-number">★</div>
        <div class="stat-label">5 estrelas no atendimento</div>
      </div>
    </div>
  </div>
</div>

<section class="quartos" id="quartos">
  <p class="section-eyebrow reveal">Acomodações</p>
  <h2 class="section-title reveal">Nossos <em>Quartos</em></h2>
  <div class="gold-line reveal"></div>
  <p class="section-sub reveal">Ambientes projetados para o seu descanso e bem-estar, com todo o conforto que você merece.</p>
  <div class="quartos-grid">
    <div class="quarto-card q1">
      <div class="quarto-bg"></div>
      <div class="quarto-overlay"></div>
      <div class="quarto-content">
        <p class="quarto-tag">Acomodação individual</p>
        <h3 class="quarto-name">Quarto Solteiro</h3>
        <p class="quarto-desc">Ideal para viajantes solo. Ambiente aconchegante com toda infraestrutura necessária para uma estadia confortável e tranquila.</p>
        <div class="quarto-amenities">
          <span class="amenity-tag">Wi-Fi</span>
          <span class="amenity-tag">AR condicionado</span>
          <span class="amenity-tag">Café da manhã</span>
        </div>
        <a href="https://wa.me/5554981500770" class="quarto-cta" target="_blank">Reservar →</a>
      </div>
    </div>
    <div class="quarto-card q2">
      <div class="quarto-bg"></div>
      <div class="quarto-overlay"></div>
      <div class="quarto-content">
        <p class="quarto-tag">Acomodação para casal</p>
        <h3 class="quarto-name">Quarto Casal</h3>
        <p class="quarto-desc">Perfeito para casais, com cama de casal e decoração sofisticada para momentos especiais e inesquecíveis.</p>
        <div class="quarto-amenities">
          <span class="amenity-tag">Wi-Fi</span>
          <span class="amenity-tag">AR condicionado</span>
          <span class="amenity-tag">Café da manhã</span>
        </div>
        <a href="https://wa.me/5554981500770" class="quarto-cta" target="_blank">Reservar →</a>
      </div>
    </div>
    <div class="quarto-card q3">
      <div class="quarto-bg"></div>
      <div class="quarto-overlay"></div>
      <div class="quarto-content">
        <p class="quarto-tag">Acomodação dupla</p>
        <h3 class="quarto-name">Quarto Duplo</h3>
        <p class="quarto-desc">Duas camas confortáveis para amigos ou família, com espaço amplo e toda a estrutura do hotel à disposição.</p>
        <div class="quarto-amenities">
          <span class="amenity-tag">Wi-Fi</span>
          <span class="amenity-tag">AR condicionado</span>
          <span class="amenity-tag">Café da manhã</span>
        </div>
        <a href="https://wa.me/5554981500770" class="quarto-cta" target="_blank">Reservar →</a>
      </div>
    </div>
  </div>
</section>

<section class="comodidades" id="comodidades">
  <p class="section-eyebrow reveal">Estrutura</p>
  <h2 class="section-title reveal">Nossas <em>Comodidades</em></h2>
  <div class="gold-line reveal"></div>
  <p class="section-sub reveal">Tudo que você precisa para uma estadia perfeita, em um só lugar.</p>
  <div class="comodidades-grid">
    <div class="comodidade-item reveal">
      <span class="comodidade-icon">☕</span>
      <h3 class="comodidade-name">Café da Manhã</h3>
      <p class="comodidade-desc">Incluso na diária com produtos frescos e variedade para começar bem o dia</p>
    </div>
    <div class="comodidade-item reveal">
      <span class="comodidade-icon">📶</span>
      <h3 class="comodidade-name">Wi-Fi Gratuito</h3>
      <p class="comodidade-desc">Internet de alta velocidade em todos os ambientes, sem custo adicional</p>
    </div>
    <div class="comodidade-item reveal">
      <span class="comodidade-icon">🚗</span>
      <h3 class="comodidade-name">Estacionamento</h3>
      <p class="comodidade-desc">Estacionamento próprio e seguro para os hóspedes com acesso facilitado</p>
    </div>
    <div class="comodidade-item reveal">
      <span class="comodidade-icon">❄️</span>
      <h3 class="comodidade-name">AR Condicionado</h3>
      <p class="comodidade-desc">Clima controlado em todos os quartos para máximo conforto durante toda a estadia</p>
    </div>
  </div>
</section>

<section class="galeria" id="galeria">
  <p class="section-eyebrow reveal">Galeria</p>
  <h2 class="section-title reveal">Conheça nossos <em>Espaços</em></h2>
  <div class="gold-line reveal"></div>
  <div class="galeria-grid">
    <div class="galeria-item"></div>
    <div class="galeria-item"></div>
    <div class="galeria-item"></div>
    <div class="galeria-item"></div>
    <div class="galeria-item"></div>
  </div>
</section>

<div class="contato" id="contato">
  <div class="contato-info">
    <p class="section-eyebrow">Localização</p>
    <h2 class="section-title">Venha nos <em>visitar</em></h2>
    <div class="contato-item">
      <div class="contato-icon">📍</div>
      <div>
        <p class="contato-label">Endereço</p>
        <p class="contato-value">Av. Fabrício de Oliveira Pilar, 928<br>David Canabarro — RS</p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">📞</div>
      <div>
        <p class="contato-label">Telefone / WhatsApp</p>
        <p class="contato-value"><a href="tel:5554981500770">(54) 98150-0770</a></p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">✉️</div>
      <div>
        <p class="contato-label">E-mail</p>
        <p class="contato-value"><a href="mailto:VipHotelDcanabarro@gmail.com">VipHotelDcanabarro@gmail.com</a></p>
      </div>
    </div>
    <div class="contato-item">
      <div class="contato-icon">🕐</div>
      <div>
        <p class="contato-label">Atendimento</p>
        <p class="contato-value">Segunda a Domingo<br>24 horas por dia</p>
      </div>
    </div>
  </div>
  <div class="contato-form">
    <p class="section-eyebrow">Reservas</p>
    <h3 class="form-title">Solicite sua <em>reserva</em></h3>
    <div class="form-row">
      <div class="form-group">
        <label>Nome completo</label>
        <input type="text" id="f-nome" placeholder="Seu nome">
      </div>
      <div class="form-group">
        <label>Telefone</label>
        <input type="tel" id="f-tel" placeholder="(54) 99999-9999">
      </div>
    </div>
    <div class="form-row">
      <div class="form-group">
        <label>Check-in</label>
        <input type="date" id="f-in">
      </div>
      <div class="form-group">
        <label>Check-out</label>
        <input type="date" id="f-out">
      </div>
    </div>
    <div class="form-group">
      <label>Tipo de quarto</label>
      <select id="f-quarto">
        <option value="">Selecione o quarto</option>
        <option>Quarto Solteiro</option>
        <option>Quarto Casal</option>
        <option>Quarto Duplo</option>
      </select>
    </div>
    <div class="form-group">
      <label>Observações</label>
      <textarea id="f-obs" rows="3" placeholder="Alguma necessidade especial?"></textarea>
    </div>
    <button class="form-submit" id="btnReserva">Enviar pelo WhatsApp</button>
  </div>
</div>

<footer>
  <div class="footer-left">© 2025 Vip Hotel David Canabarro.<br>Todos os direitos reservados.</div>
  <div class="footer-logo">VIP HOTEL</div>
  <div class="footer-right">
    <a href="#inicio">Início</a>
    <a href="#quartos">Quartos</a>
    <a href="#contato">Contato</a>
  </div>
</footer>

<script>
  const cursor = document.getElementById('cursor');
  const ring = document.getElementById('cursorRing');
  let mx=0,my=0,rx=0,ry=0;
  document.addEventListener('mousemove',e=>{
    mx=e.clientX; my=e.clientY;
    cursor.style.left=mx+'px'; cursor.style.top=my+'px';
  });
  (function animRing(){
    rx+=(mx-rx)*0.12; ry+=(my-ry)*0.12;
    ring.style.left=rx+'px'; ring.style.top=ry+'px';
    requestAnimationFrame(animRing);
  })();
  document.querySelectorAll('a,button').forEach(el=>{
    el.addEventListener('mouseenter',()=>{
      cursor.style.transform='translate(-50%,-50%) scale(2)';
      ring.style.width='56px'; ring.style.height='56px'; ring.style.opacity='0.25';
    });
    el.addEventListener('mouseleave',()=>{
      cursor.style.transform='translate(-50%,-50%) scale(1)';
      ring.style.width='36px'; ring.style.height='36px'; ring.style.opacity='0.5';
    });
  });

  window.addEventListener('scroll',()=>{
    document.getElementById('navbar').classList.toggle('scrolled', window.scrollY>60);
  });

  const observer = new IntersectionObserver(entries=>{
    entries.forEach((e,i)=>{
      if(e.isIntersecting){
        setTimeout(()=>e.target.classList.add('visible'), i*100);
        observer.unobserve(e.target);
      }
    });
  },{threshold:0.12});
  document.querySelectorAll('.reveal').forEach(el=>observer.observe(el));

  document.getElementById('btnReserva').addEventListener('click',()=>{
    const nome = document.getElementById('f-nome').value || 'Não informado';
    const quarto = document.getElementById('f-quarto').value || 'Não selecionado';
    const checkin = document.getElementById('f-in').value || 'Não informado';
    const checkout = document.getElementById('f-out').value || 'Não informado';
    const obs = document.getElementById('f-obs').value;
    let msg = `Olá! Gostaria de fazer uma reserva no Vip Hotel.\n\n👤 Nome: ${nome}\n🛏️ Quarto: ${quarto}\n📅 Check-in: ${checkin}\n📅 Check-out: ${checkout}`;
    if(obs) msg += `\n📝 Observações: ${obs}`;
    window.open('https://wa.me/5554981500770?text='+encodeURIComponent(msg),'_blank');
  });
</script>
</body>
</html>
