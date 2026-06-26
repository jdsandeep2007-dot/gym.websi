<!DOCTYPE html>
<html lang="ta">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>✨ Universe Community</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700;900&family=Rajdhani:wght@300;400;600&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  :root {
    --neon-blue: #00f5ff;
    --neon-purple: #bf00ff;
    --neon-pink: #ff00aa;
    --neon-gold: #ffd700;
    --glass-bg: rgba(255,255,255,0.05);
    --glass-border: rgba(255,255,255,0.15);
  }

  /* ── LOADING SCREEN ── */
  #loader {
    position: fixed; inset: 0; z-index: 9999;
    background: #000;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    transition: opacity 0.8s ease, visibility 0.8s ease;
  }
  #loader.hide { opacity: 0; visibility: hidden; }
  .loader-ring {
    width: 80px; height: 80px;
    border: 3px solid rgba(0,245,255,0.2);
    border-top-color: var(--neon-blue);
    border-radius: 50%;
    animation: spin 1s linear infinite;
    margin-bottom: 20px;
  }
  .loader-text {
    font-family: 'Orbitron', sans-serif;
    color: var(--neon-blue);
    font-size: 14px;
    letter-spacing: 4px;
    text-transform: uppercase;
    animation: pulse 1.2s ease-in-out infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }
  @keyframes pulse { 0%,100%{opacity:0.4} 50%{opacity:1} }

  /* ── BASE ── */
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Rajdhani', sans-serif;
    background: #000;
    color: #fff;
    overflow-x: hidden;
  }

  /* ── CANVAS ── */
  #starCanvas {
    position: fixed; inset: 0; z-index: 0;
    pointer-events: none;
  }

  /* ── NEBULA BG ── */
  .nebula {
    position: fixed; inset: 0; z-index: 0;
    background:
      radial-gradient(ellipse 60% 50% at 20% 30%, rgba(191,0,255,0.18) 0%, transparent 60%),
      radial-gradient(ellipse 50% 60% at 80% 70%, rgba(0,245,255,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 40% 40% at 50% 10%, rgba(255,0,170,0.1) 0%, transparent 55%),
      #000;
  }

  /* ── MUSIC BTN ── */
  #musicBtn {
    position: fixed; top: 18px; right: 18px; z-index: 1000;
    width: 46px; height: 46px;
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    border-radius: 50%;
    backdrop-filter: blur(12px);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 20px;
    transition: all 0.3s;
    box-shadow: 0 0 15px rgba(0,245,255,0.3);
  }
  #musicBtn:hover { box-shadow: 0 0 25px var(--neon-blue); transform: scale(1.1); }

  /* ── HERO SECTION ── */
  .hero {
    position: relative; z-index: 10;
    min-height: 100vh;
    display: flex; flex-direction: column;
    align-items: center; justify-content: center;
    padding: 40px 20px;
    text-align: center;
  }

  /* ── LOGO ── */
  .logo-wrap {
    margin-bottom: 30px;
    opacity: 0; animation: fadeUp 1s 0.5s forwards;
  }
  .logo-ring {
    width: 110px; height: 110px;
    margin: 0 auto 12px;
    position: relative;
    display: flex; align-items: center; justify-content: center;
  }
  .logo-ring::before, .logo-ring::after {
    content: '';
    position: absolute; inset: 0;
    border-radius: 50%;
    border: 2px solid transparent;
  }
  .logo-ring::before {
    border-top-color: var(--neon-blue);
    border-right-color: var(--neon-blue);
    animation: spin 3s linear infinite;
  }
  .logo-ring::after {
    inset: 8px;
    border-bottom-color: var(--neon-purple);
    border-left-color: var(--neon-purple);
    animation: spin 2s linear infinite reverse;
  }
  .logo-icon {
    font-size: 44px;
    filter: drop-shadow(0 0 12px var(--neon-blue));
    animation: float 4s ease-in-out infinite;
  }
  .logo-name {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(13px,3vw,17px);
    letter-spacing: 6px;
    color: var(--neon-blue);
    text-shadow: 0 0 20px var(--neon-blue);
    text-transform: uppercase;
  }
  @keyframes float { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-8px)} }

  /* ── HEADLINE ── */
  .headline {
    opacity: 0; animation: fadeUp 1s 0.8s forwards;
    margin-bottom: 18px;
  }
  .headline h1 {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(28px, 6vw, 64px);
    font-weight: 900;
    line-height: 1.15;
    background: linear-gradient(135deg, #fff 0%, var(--neon-blue) 40%, var(--neon-purple) 70%, var(--neon-pink) 100%);
    -webkit-background-clip: text; background-clip: text;
    -webkit-text-fill-color: transparent;
    text-shadow: none;
    filter: drop-shadow(0 0 30px rgba(0,245,255,0.5));
  }
  .headline p {
    margin-top: 14px;
    font-size: clamp(14px, 2.5vw, 20px);
    color: rgba(255,255,255,0.7);
    letter-spacing: 2px;
    font-weight: 300;
  }

  /* ── GLASSMORPHISM CARD ── */
  .glass-card {
    opacity: 0; animation: fadeUp 1s 1.1s forwards;
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    backdrop-filter: blur(20px);
    -webkit-backdrop-filter: blur(20px);
    border-radius: 24px;
    padding: clamp(24px,5vw,48px) clamp(20px,6vw,60px);
    max-width: 640px; width: 100%;
    margin: 0 auto 36px;
    box-shadow:
      0 0 40px rgba(0,245,255,0.08),
      0 0 80px rgba(191,0,255,0.06),
      inset 0 1px 0 rgba(255,255,255,0.1);
    position: relative; overflow: hidden;
  }
  .glass-card::before {
    content: '';
    position: absolute; top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: conic-gradient(from 0deg, transparent 0%, rgba(0,245,255,0.03) 25%, transparent 50%);
    animation: rotateBg 8s linear infinite;
  }
  @keyframes rotateBg { to { transform: rotate(360deg); } }

  .stats-row {
    display: flex; justify-content: center; gap: clamp(20px,5vw,50px);
    margin-bottom: 28px; flex-wrap: wrap;
  }
  .stat { text-align: center; }
  .stat-num {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(22px,4vw,36px);
    font-weight: 700;
    color: var(--neon-gold);
    text-shadow: 0 0 20px var(--neon-gold), 0 0 40px rgba(255,215,0,0.4);
    display: block;
  }
  .stat-label {
    font-size: 12px; letter-spacing: 3px;
    color: rgba(255,255,255,0.5);
    text-transform: uppercase;
  }
  .divider { width: 1px; background: var(--glass-border); align-self: stretch; }

  .features {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(120px,1fr));
    gap: 12px; margin-bottom: 10px;
  }
  .feat-item {
    background: rgba(255,255,255,0.04);
    border: 1px solid rgba(255,255,255,0.08);
    border-radius: 12px;
    padding: 12px 8px; text-align: center;
    font-size: 12px; letter-spacing: 1px;
    color: rgba(255,255,255,0.7);
    transition: all 0.3s;
  }
  .feat-item:hover {
    background: rgba(0,245,255,0.08);
    border-color: rgba(0,245,255,0.3);
    color: var(--neon-blue);
    transform: translateY(-2px);
  }
  .feat-icon { font-size: 20px; display: block; margin-bottom: 5px; }

  /* ── BUTTONS ── */
  .btn-group {
    opacity: 0; animation: fadeUp 1s 1.4s forwards;
    display: flex; flex-direction: column; align-items: center; gap: 14px;
    width: 100%; max-width: 400px; margin: 0 auto;
  }

  .btn-primary {
    position: relative; overflow: hidden;
    width: 100%; padding: 18px 40px;
    background: linear-gradient(135deg, #0a0a2e, #1a0a3e);
    border: 2px solid var(--neon-blue);
    border-radius: 50px;
    color: #fff;
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(13px,2.5vw,16px);
    font-weight: 700;
    letter-spacing: 3px;
    cursor: pointer;
    transition: all 0.3s;
    text-decoration: none; display: inline-block; text-align: center;
    box-shadow:
      0 0 20px rgba(0,245,255,0.4),
      0 0 40px rgba(0,245,255,0.2),
      inset 0 0 20px rgba(0,245,255,0.05);
  }
  .btn-primary::before {
    content: '';
    position: absolute; top: 50%; left: -100%;
    width: 60%; height: 100%;
    background: linear-gradient(90deg, transparent, rgba(255,255,255,0.15), transparent);
    transform: translateY(-50%) skewX(-20deg);
    transition: left 0.6s;
  }
  .btn-primary:hover::before { left: 150%; }
  .btn-primary:hover {
    transform: translateY(-3px) scale(1.02);
    box-shadow: 0 0 35px rgba(0,245,255,0.7), 0 0 70px rgba(0,245,255,0.3);
    border-color: #fff;
  }

  .btn-whatsapp {
    width: 100%; padding: 16px 40px;
    background: linear-gradient(135deg, #075e54, #128c7e);
    border: 2px solid #25d366;
    border-radius: 50px;
    color: #fff;
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(12px,2.5vw,14px);
    font-weight: 700;
    letter-spacing: 2px;
    cursor: pointer;
    text-decoration: none; display: flex;
    align-items: center; justify-content: center; gap: 10px;
    transition: all 0.3s;
    box-shadow: 0 0 20px rgba(37,211,102,0.4);
  }
  .btn-whatsapp:hover {
    transform: translateY(-3px);
    box-shadow: 0 0 35px rgba(37,211,102,0.7);
  }
  .wa-icon { font-size: 22px; }

  /* ── SCROLL SECTIONS ── */
  .section {
    position: relative; z-index: 10;
    padding: clamp(60px,10vw,100px) 20px;
    text-align: center;
  }
  .section-inner { max-width: 900px; margin: 0 auto; }
  .section-title {
    font-family: 'Orbitron', sans-serif;
    font-size: clamp(20px,4vw,36px);
    font-weight: 700;
    color: var(--neon-blue);
    text-shadow: 0 0 20px var(--neon-blue);
    letter-spacing: 4px;
    margin-bottom: 14px;
    text-transform: uppercase;
  }
  .section-sub {
    color: rgba(255,255,255,0.55);
    font-size: clamp(13px,2vw,16px);
    letter-spacing: 2px;
    margin-bottom: 40px;
  }

  /* Scroll-reveal */
  .reveal { opacity: 0; transform: translateY(40px); transition: opacity 0.8s, transform 0.8s; }
  .reveal.visible { opacity: 1; transform: none; }

  /* ── BENEFITS GRID ── */
  .benefits-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px,1fr));
    gap: 20px;
  }
  .benefit-card {
    background: var(--glass-bg);
    border: 1px solid var(--glass-border);
    border-radius: 16px;
    padding: 28px 20px;
    backdrop-filter: blur(12px);
    transition: all 0.3s;
  }
  .benefit-card:hover {
    border-color: var(--neon-purple);
    box-shadow: 0 0 25px rgba(191,0,255,0.3);
    transform: translateY(-5px);
  }
  .benefit-icon { font-size: 36px; margin-bottom: 12px; display: block; }
  .benefit-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 13px; letter-spacing: 2px;
    color: var(--neon-blue); margin-bottom: 8px;
  }
  .benefit-desc { font-size: 13px; color: rgba(255,255,255,0.55); line-height: 1.6; }

  /* ── NEON DIVIDER ── */
  .neon-line {
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--neon-blue), var(--neon-purple), transparent);
    margin: 0 auto;
    max-width: 600px;
    box-shadow: 0 0 10px var(--neon-blue);
    opacity: 0.5;
  }

  /* ── FOOTER ── */
  footer {
    position: relative; z-index: 10;
    background: rgba(0,0,0,0.6);
    border-top: 1px solid rgba(0,245,255,0.15);
    padding: 36px 20px 28px;
    text-align: center;
    backdrop-filter: blur(10px);
  }
  .footer-logo {
    font-family: 'Orbitron', sans-serif;
    font-size: 18px; letter-spacing: 6px;
    color: var(--neon-blue);
    text-shadow: 0 0 15px var(--neon-blue);
    margin-bottom: 14px;
  }
  .footer-links {
    display: flex; justify-content: center; gap: 28px;
    flex-wrap: wrap; margin-bottom: 18px;
  }
  .footer-links a {
    font-size: 12px; letter-spacing: 2px;
    color: rgba(255,255,255,0.4);
    text-decoration: none; text-transform: uppercase;
    transition: color 0.3s;
  }
  .footer-links a:hover { color: var(--neon-blue); }
  .footer-copy {
    font-size: 11px; letter-spacing: 2px;
    color: rgba(255,255,255,0.25);
  }

  /* ── ANIMATIONS ── */
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* ── SCROLL TO TOP ── */
  #scrollTop {
    position: fixed; bottom: 24px; right: 18px; z-index: 999;
    width: 44px; height: 44px;
    background: var(--glass-bg);
    border: 1px solid rgba(0,245,255,0.3);
    border-radius: 50%;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    backdrop-filter: blur(10px);
    opacity: 0; pointer-events: none;
    transition: all 0.3s;
    color: var(--neon-blue);
    box-shadow: 0 0 15px rgba(0,245,255,0.2);
  }
  #scrollTop.show { opacity: 1; pointer-events: auto; }
  #scrollTop:hover { box-shadow: 0 0 25px var(--neon-blue); transform: translateY(-3px); }

  @media (max-width: 480px) {
    .stats-row { gap: 16px; }
    .divider { display: none; }
  }
</style>
</head>
<body>

<!-- LOADING SCREEN -->
<div id="loader">
  <div class="loader-ring"></div>
  <div class="loader-text">Universe Loading...</div>
</div>

<!-- STARS CANVAS -->
<canvas id="starCanvas"></canvas>
<div class="nebula"></div>

<!-- MUSIC BUTTON -->
<button id="musicBtn" title="Music On/Off">🔇</button>

<!-- SCROLL TO TOP -->
<button id="scrollTop">↑</button>

<!-- HERO -->
<section class="hero">
  <!-- ANIMATED LOGO -->
  <div class="logo-wrap">
    <div class="logo-ring">
      <span class="logo-icon">🌌</span>
    </div>
    <div class="logo-name">Universe Community</div>
  </div>

  <!-- HEADLINE -->
  <div class="headline">
    <h1>WELCOME TO<br>THE UNIVERSE</h1>
    <p>உலகின் சிறந்த தமிழ் Community-யில் சேருங்கள்</p>
  </div>

  <!-- GLASS CARD -->
  <div class="glass-card">
    <div class="stats-row">
      <div class="stat">
        <span class="stat-num" id="memberCount">0</span>
        <span class="stat-label">Members</span>
      </div>
      <div class="divider"></div>
      <div class="stat">
        <span class="stat-num">24/7</span>
        <span class="stat-label">Active</span>
      </div>
      <div class="divider"></div>
      <div class="stat">
        <span class="stat-num">100%</span>
        <span class="stat-label">Free</span>
      </div>
    </div>

    <div class="features">
      <div class="feat-item"><span class="feat-icon">🎓</span>Learning</div>
      <div class="feat-item"><span class="feat-icon">💼</span>Jobs</div>
      <div class="feat-item"><span class="feat-icon">🤝</span>Network</div>
      <div class="feat-item"><span class="feat-icon">🎁</span>Offers</div>
      <div class="feat-item"><span class="feat-icon">🔥</span>Updates</div>
    </div>
  </div>

  <!-- BUTTONS -->
  <div class="btn-group">
    <a href="#join" class="btn-primary">🚀 &nbsp; JOIN NOW — FREE</a>
    <a href="https://chat.whatsapp.com/your-group-link" class="btn-whatsapp" target="_blank">
      <span class="wa-icon">📱</span> WhatsApp-ல் Join செய்யுங்கள்
    </a>
  </div>
</section>

<!-- BENEFITS SECTION -->
<div class="neon-line"></div>

<section class="section" id="join">
  <div class="section-inner reveal">
    <div class="section-title">🌟 நீங்கள் என்ன பெறுவீர்கள்?</div>
    <div class="section-sub">Join பண்ணி இந்த Benefits எல்லாம் Unlock செய்யுங்கள்</div>
    <div class="benefits-grid">
      <div class="benefit-card">
        <span class="benefit-icon">🎯</span>
        <div class="benefit-title">Daily Tips</div>
        <div class="benefit-desc">தினமும் Career & Tech Tips பெறுங்கள்</div>
      </div>
      <div class="benefit-card">
        <span class="benefit-icon">💡</span>
        <div class="benefit-title">Exclusive Content</div>
        <div class="benefit-desc">Members மட்டும் கிடைக்கும் Special Content</div>
      </div>
      <div class="benefit-card">
        <span class="benefit-icon">🤖</span>
        <div class="benefit-title">AI & Tech</div>
        <div class="benefit-desc">Latest AI Tools & Technology Updates</div>
      </div>
      <div class="benefit-card">
        <span class="benefit-icon">🏆</span>
        <div class="benefit-title">Giveaways</div>
        <div class="benefit-desc">Monthly prizes & special giveaways</div>
      </div>
      <div class="benefit-card">
        <span class="benefit-icon">📚</span>
        <div class="benefit-title">Free Resources</div>
        <div class="benefit-desc">E-books, Courses & Study Materials</div>
      </div>
      <div class="benefit-card">
        <span class="benefit-icon">🌐</span>
        <div class="benefit-title">Global Network</div>
        <div class="benefit-desc">உலகெங்கும் உள்ள Tamilians-உடன் Connect</div>
      </div>
    </div>
  </div>
</section>

<div class="neon-line"></div>

<!-- CTA SECTION -->
<section class="section">
  <div class="section-inner reveal">
    <div class="section-title">🚀 Ready to Launch?</div>
    <div class="section-sub">உங்கள் Journey இப்போதே தொடங்குங்கள் — It's FREE!</div>
    <div style="display:flex;flex-direction:column;align-items:center;gap:14px;max-width:380px;margin:0 auto;">
      <a href="https://chat.whatsapp.com/your-group-link" class="btn-whatsapp" target="_blank" style="width:100%">
        <span class="wa-icon">📱</span> WhatsApp Group Join
      </a>
      <a href="#" class="btn-primary" style="width:100%">⭐ &nbsp; Telegram Channel</a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-logo">✦ UNIVERSE ✦</div>
  <div class="footer-links">
    <a href="#">About</a>
    <a href="#">Privacy</a>
    <a href="#">Contact</a>
    <a href="#">Terms</a>
  </div>
  <div class="footer-copy">© 2026 Universe Community • Made with ❤️ for Tamil People</div>
</footer>

<!-- AUDIO -->
<audio id="bgMusic" loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-9.mp3" type="audio/mpeg">
</audio>

<script>
// ── LOADER ──
window.addEventListener('load', () => {
  setTimeout(() => {
    document.getElementById('loader').classList.add('hide');
  }, 1800);
});

// ── STARS CANVAS ──
const canvas = document.getElementById('starCanvas');
const ctx = canvas.getContext('2d');
let W, H, stars = [], shootingStars = [];

function resize() {
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight;
}
resize();
window.addEventListener('resize', resize);

// Regular stars
for (let i = 0; i < 220; i++) {
  stars.push({
    x: Math.random() * 1920,
    y: Math.random() * 1080,
    r: Math.random() * 1.8 + 0.2,
    o: Math.random(),
    d: Math.random() * 0.008 + 0.002,
    hue: Math.random() > 0.8 ? `hsl(${180+Math.random()*80},100%,80%)` : '#fff',
    vx: (Math.random() - 0.5) * 0.08,
    vy: (Math.random() - 0.5) * 0.08
  });
}

// Shooting star factory
function spawnShoot() {
  if (shootingStars.length < 3 && Math.random() < 0.015) {
    const y = Math.random() * H * 0.6;
    shootingStars.push({ x: -20, y, vx: 8 + Math.random()*6, vy: 2+Math.random()*3, len: 80+Math.random()*60, o: 1 });
  }
}

function drawStars() {
  ctx.clearRect(0, 0, W, H);
  const scaleX = W / 1920, scaleY = H / 1080;

  stars.forEach(s => {
    s.x += s.vx; s.y += s.vy;
    if (s.x < 0) s.x = 1920; if (s.x > 1920) s.x = 0;
    if (s.y < 0) s.y = 1080; if (s.y > 1080) s.y = 0;
    s.o += s.d;
    if (s.o > 1 || s.o < 0.1) s.d *= -1;

    ctx.beginPath();
    ctx.arc(s.x * scaleX, s.y * scaleY, s.r * Math.min(scaleX, scaleY), 0, Math.PI * 2);
    ctx.fillStyle = s.hue;
    ctx.globalAlpha = s.o;
    ctx.fill();
  });

  // Shooting stars
  spawnShoot();
  shootingStars = shootingStars.filter(s => s.o > 0);
  shootingStars.forEach(s => {
    ctx.globalAlpha = s.o;
    const grad = ctx.createLinearGradient(s.x, s.y, s.x - s.len, s.y - s.len * 0.4);
    grad.addColorStop(0, 'rgba(255,255,255,0.9)');
    grad.addColorStop(1, 'transparent');
    ctx.strokeStyle = grad;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(s.x, s.y);
    ctx.lineTo(s.x - s.len, s.y - s.len * 0.4);
    ctx.stroke();
    s.x += s.vx; s.y += s.vy; s.o -= 0.02;
  });

  ctx.globalAlpha = 1;
  requestAnimationFrame(drawStars);
}
drawStars();

// ── MUSIC ──
const music = document.getElementById('bgMusic');
const musicBtn = document.getElementById('musicBtn');
let playing = false;

musicBtn.addEventListener('click', () => {
  if (!playing) {
    music.volume = 0.3;
    music.play().then(() => { playing = true; musicBtn.textContent = '🔊'; })
             .catch(() => {});
  } else {
    music.pause(); playing = false; musicBtn.textContent = '🔇';
  }
});

// ── COUNTER ANIMATION ──
function animateCount(el, target, duration) {
  let start = 0, step = target / (duration / 16);
  const timer = setInterval(() => {
    start += step;
    if (start >= target) { el.textContent = target.toLocaleString() + '+'; clearInterval(timer); }
    else el.textContent = Math.floor(start).toLocaleString();
  }, 16);
}
setTimeout(() => animateCount(document.getElementById('memberCount'), 12500, 2000), 2000);

// ── SCROLL REVEAL ──
const reveals = document.querySelectorAll('.reveal');
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); } });
}, { threshold: 0.15 });
reveals.forEach(r => observer.observe(r));

// ── SCROLL TO TOP ──
const scrollBtn = document.getElementById('scrollTop');
window.addEventListener('scroll', () => {
  scrollBtn.classList.toggle('show', window.scrollY > 400);
});
scrollBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));
</script>
</body>
</html>
