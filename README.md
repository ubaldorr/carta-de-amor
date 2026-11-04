<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para Ti 💖</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Georgia', serif;
    background: linear-gradient(135deg, #ffd6e8 0%, #ffb3d1 50%, #ff85a2 100%);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  /* Corazones flotantes de fondo */
  .hearts-bg {
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }
  .hearts-bg span {
    position: absolute;
    color: rgba(255, 255, 255, 0.6);
    font-size: 24px;
    animation: floatUp linear infinite;
    bottom: -50px;
  }
  @keyframes floatUp {
    0% { transform: translateY(0) rotate(0deg); opacity: 0; }
    10% { opacity: 1; }
    100% { transform: translateY(-110vh) rotate(360deg); opacity: 0; }
  }

  /* Página principal */
  .page {
    display: none;
    padding: 40px 20px;
    max-width: 1100px;
    margin: 0 auto;
    position: relative;
    z-index: 1;
    animation: fadeIn 0.8s ease;
  }
  .page.active { display: block; }

  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* Encabezado */
  h1 {
    text-align: center;
    font-size: 3em;
    color: #c2185b;
    text-shadow: 2px 2px 8px rgba(255, 255, 255, 0.8);
    margin-bottom: 20px;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.05); }
  }

  .intro {
    text-align: center;
    font-size: 1.2em;
    color: #880e4f;
    line-height: 1.8;
    background: rgba(255, 255, 255, 0.75);
    padding: 25px;
    border-radius: 20px;
    margin-bottom: 40px;
    box-shadow: 0 8px 20px rgba(194, 24, 91, 0.2);
    backdrop-filter: blur(5px);
  }

  /* Botones */
  .buttons-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 25px;
    margin-top: 30px;
  }

  .btn-card {
    background: linear-gradient(145deg, #ffffff, #ffe4ec);
    border: 3px solid #ff85a2;
    border-radius: 20px;
    padding: 30px 20px;
    text-align: center;
    cursor: pointer;
    transition: all 0.4s ease;
    box-shadow: 0 6px 15px rgba(194, 24, 91, 0.2);
    position: relative;
    overflow: hidden;
  }
  .btn-card::before {
    content: '';
    position: absolute;
    top: 50%; left: 50%;
    width: 0; height: 0;
    background: rgba(255, 133, 162, 0.3);
    border-radius: 50%;
    transform: translate(-50%, -50%);
    transition: width 0.5s, height 0.5s;
  }
  .btn-card:hover::before { width: 300px; height: 300px; }
  .btn-card:hover {
    transform: translateY(-8px) scale(1.03);
    box-shadow: 0 12px 25px rgba(194, 24, 91, 0.4);
  }
  .btn-card span {
    font-size: 3em;
    display: block;
    margin-bottom: 10px;
    position: relative;
  }
  .btn-card h3 {
    color: #c2185b;
    font-size: 1.4em;
    position: relative;
  }

  /* Página de contenido */
  .content-page {
    background: rgba(255, 255, 255, 0.9);
    border-radius: 25px;
    padding: 40px 30px;
    box-shadow: 0 10px 30px rgba(194, 24, 91, 0.3);
    margin-top: 20px;
  }

  .content-page h2 {
    text-align: center;
    font-size: 2.5em;
    color: #c2185b;
    margin-bottom: 25px;
    border-bottom: 3px dashed #ff85a2;
    padding-bottom: 15px;
  }

  .content-page .mensaje {
    font-size: 1.15em;
    line-height: 1.9;
    color: #4a0e2a;
    text-align: justify;
    margin-bottom: 30px;
    padding: 20px;
    background: rgba(255, 214, 232, 0.4);
    border-left: 5px solid #ff85a2;
    border-radius: 10px;
  }

  /* Galería de fotos */
  .galeria {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
    gap: 15px;
    margin-top: 20px;
  }
  .galeria .foto {
    aspect-ratio: 1/1;
    background: linear-gradient(135deg, #ffe4ec, #ffb3d1);
    border-radius: 15px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #c2185b;
    font-size: 2em;
    border: 3px dashed #ff85a2;
    cursor: pointer;
    transition: transform 0.3s, box-shadow 0.3s;
    overflow: hidden;
  }
  .galeria .foto:hover {
    transform: scale(1.05) rotate(2deg);
    box-shadow: 0 8px 20px rgba(194, 24, 91, 0.4);
  }
  .galeria .foto img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  /* Botón volver */
  .btn-volver {
    display: inline-block;
    margin-top: 30px;
    padding: 12px 30px;
    background: linear-gradient(145deg, #ff5c8d, #c2185b);
    color: white;
    border: none;
    border-radius: 30px;
    font-size: 1em;
    cursor: pointer;
    transition: all 0.3s;
    font-family: inherit;
    box-shadow: 0 5px 15px rgba(194, 24, 91, 0.4);
  }
  .btn-volver:hover {
    transform: translateY(-3px);
    box-shadow: 0 8px 20px rgba(194, 24, 91, 0.6);
  }

  /* Control de audio */
  .audio-control {
    position: fixed;
    bottom: 20px;
    right: 20px;
    background: rgba(255, 255, 255, 0.9);
    border: 2px solid #ff85a2;
    border-radius: 50%;
    width: 55px;
    height: 55px;
    font-size: 1.5em;
    cursor: pointer;
    z-index: 100;
    box-shadow: 0 5px 15px rgba(194, 24, 91, 0.3);
    transition: transform 0.3s;
  }
  .audio-control:hover { transform: scale(1.1); }

  /* Responsive */
  @media (max-width: 600px) {
    h1 { font-size: 2em; }
    .content-page h2 { font-size: 1.8em; }
    .content-page { padding: 25px 18px; }
  }
</style>
</head>
<body>

<!-- Corazones de fondo -->
<div class="hearts-bg" id="heartsBg"></div>

<!-- ============ PÁGINA PRINCIPAL ============ -->
<div class="page active" id="inicio">
  <h1>💖 Para Ti, Mi Amor 💖</h1>
  <div class="intro">
    Bienvenida a este pequeño rincón hecho con el corazón.<br>
    Cada botón guarda un pedacito de lo que siento por ti.<br>
    Toca uno y déjate llevar por la música y los recuerdos ✨
  </div>

  <div class="buttons-grid">
    <div class="btn-card" onclick="abrirPagina('pag1')">
      <span>💌</span>
      <h3>Lo Que Siento</h3>
    </div>
    <div class="btn-card" onclick="abrirPagina('pag2')">
      <span>📸</span>
      <h3>Nuestros Momentos</h3>
    </div>
    <div class="btn-card" onclick="abrirPagina('pag3')">
      <span>🌙</span>
      <h3>Cartas de Noche</h3>
    </div>
    <div class="btn-card" onclick="abrirPagina('pag4')">
      <span>♾️</span>
      <h3>Para Siempre</h3>
    </div>
  </div>
</div>

<!-- ============ PÁGINA 1 ============ -->
<div class="page" id="pag1">
  <div class="content-page">
    <h2>💌 Lo Que Siento</h2>
    <div class="mensaje">
      Desde que llegaste a mi vida, todo tiene más color, más sentido y más música.<br><br>
      No sé explicar con palabras exactas lo que siento, pero cada vez que pienso en ti
      mi corazón sonríe. Eres mi lugar favorito, mi pensamiento de cada mañana y mi
      último suspiro de la noche.<br><br>
      Gracias por existir, por elegirme y por dejarme amarte así. 💖
    </div>
    <h3 style="color:#c2185b; margin-bottom:15px;">📷 Nuestros recuerdos</h3>
    <div class="galeria">
      <div class="foto">📷</div>
      <div class="foto">💕</div>
      <div class="foto">🌸</div>
      <div class="foto">✨</div>
    </div>
    <button class="btn-volver" onclick="volverInicio()">← Volver al inicio</button>
  </div>
</div>

<!-- ============ PÁGINA 2 ============ -->
<div class="page" id="pag2">
  <div class="content-page">
    <h2>📸 Nuestros Momentos</h2>
    <div class="mensaje">
      Cada foto es un instante que se quedó para siempre en mi memoria.<br><br>
      Las risas, los abrazos, esas miradas que no necesitan palabras...
      todo contigo se vuelve mágico. Aquí irán nuestros recuerdos más bonitos,
      los que me recuerdan lo afortunado que soy de tenerte.
    </div>
    <div class="galeria">
      <div class="foto">📸</div>
      <div class="foto">🥰</div>
      <div class="foto">🌹</div>
      <div class="foto">💫</div>
      <div class="foto">🎶</div>
      <div class="foto">💐</div>
    </div>
    <button class="btn-volver" onclick="volverInicio()">← Volver al inicio</button>
  </div>
</div>

<!-- ============ PÁGINA 3 ============ -->
<div class="page" id="pag3">
  <div class="content-page">
    <h2>🌙 Cartas de Noche</h2>
    <div class="mensaje">
      Cuando el mundo se calla y solo quedan las estrellas, me pongo a pensar en ti.<br><br>
      En esas noches que hablamos hasta tarde, en tu voz que me tranquiliza,
      en cómo cambia la noche cuando estás cerca.<br><br>
      Si pudiera pedir un deseo, siempre sería el mismo:
      que cada noche termine con tu nombre en mis labios. 🌙
    </div>
    <div class="galeria">
      <div class="foto">🌙</div>
      <div class="foto">⭐</div>
      <div class="foto">💭</div>
      <div class="foto">🕯️</div>
    </div>
    <button class="btn-volver" onclick="volverInicio()">← Volver al inicio</button>
  </div>
</div>

<!-- ============ PÁGINA 4 ============ -->
<div class="page" id="pag4">
  <div class="content-page">
    <h2>♾️ Para Siempre</h2>
    <div class="mensaje">
      No sé cuánto tiempo dure la vida, pero sí sé con quién quiero vivirla.<br><br>
      Quiero envejecer contigo, seguir descubriéndote, seguir riéndonos de tonterías
      y seguir diciéndote "te amo" en cada mañana.<br><br>
      Si el amor fuera una promesa, la mía ya está escrita solo para ti. ♾️💖
    </div>
    <div class="galeria">
      <div class="foto">💍</div>
      <div class="foto">👫</div>
      <div class="foto">🏡</div>
      <div class="foto">♾️</div>
    </div>
    <button class="btn-volver" onclick="volverInicio()">← Volver al inicio</button>
  </div>
</div>

<!-- Control de audio flotante -->
<button class="audio-control" id="audioBtn" onclick="toggleAudio()" title="Pausar / Reproducir">🔊</button>

<!-- Reproductor de fondo -->
<audio id="bgMusic" loop></audio>

<script>
  /* ====== MÚSICA PARA CADA PÁGINA ====== */
  // 👇 Reemplaza estas URLs por tus propios archivos de música (o links directos)
  const canciones = {
    inicio: "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3",
    pag1:   "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-2.mp3",
    pag2:   "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-3.mp3",
    pag3:   "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-4.mp3",
    pag4:   "https://www.soundhelix.com/examples/mp3/SoundHelix-Song-5.mp3"
  };

  const audio = document.getElementById('bgMusic');
  const audioBtn = document.getElementById('audioBtn');
  let reproduciendo = true;

  function reproducirCancion(nombre) {
    audio.src = canciones[nombre];
    audio.volume = 0.6;
    audio.play().catch(() => {
      // El navegador bloquea autoplay hasta que el usuario interactúe
      audioBtn.textContent = "▶️";
      reproduciendo = false;
    });
    audioBtn.textContent = "🔊";
    reproduciendo = true;
  }

  function toggleAudio() {
    if (reproduciendo) {
      audio.pause();
      audioBtn.textContent = "🔇";
    } else {
      audio.play();
      audioBtn.textContent = "🔊";
    }
    reproduciendo = !reproduciendo;
  }

  /* ====== NAVEGACIÓN ENTRE PÁGINAS ====== */
  function abrirPagina(id) {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById(id).classList.add('active');
    reproducirCancion(id);
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  function volverInicio() {
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('inicio').classList.add('active');
    reproducirCancion('inicio');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }

  /* ====== ANIMACIÓN DE CORAZONES ====== */
  const heartsBg = document.getElementById('heartsBg');
  const emojis = ['💖','💕','💗','🌸','✨','💘','❤️'];
  for (let i = 0; i < 25; i++) {
    const span = document.createElement('span');
    span.textContent = emojis[Math.floor(Math.random() * emojis.length)];
    span.style.left = Math.random() * 100 + '%';
    span.style.fontSize = (12 + Math.random() * 24) + 'px';
    span.style.animationDuration = (8 + Math.random() * 10) + 's';
    span.style.animationDelay = Math.random() * 10 + 's';
    heartsBg.appendChild(span);
  }

  /* ====== INICIAR MÚSICA AL PRIMER CLIC (por restricciones del navegador) ====== */
  document.body.addEventListener('click', function iniciar() {
    if (!audio.src) {
      reproducirCancion('inicio');
    }
    document.body.removeEventListener('click', iniciar);
  }, { once: true });

  /* Reproducir al cargar (puede ser bloqueado, se activa al primer clic) */
  window.addEventListener('load', () => {
    reproducirCancion('inicio');
  });
</script>

</body>
</html>
