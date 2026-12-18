
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy Mothers Day My Beloved Mom - 22 Desember 2026</title>
  <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Playfair+Display:ital,wght@0,500;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-1: #fdf2f5;
      --bg-2: #f9dbe3;
      --accent: #c84b6b;
      --accent-dark: #9e324f;
      --gold: #d4a373;
      --paper: #fffaf0;
      --text: #3d2c2e;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: 'Plus Jakarta Sans', sans-serif;
      background: radial-gradient(circle at top, var(--bg-1), var(--bg-2));
      color: var(--text);
      overflow-x: hidden;
      padding: 20px;
      position: relative;
    }

    /* Kelopak bunga melayang */
    .petals {
      position: fixed;
      inset: 0;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }
    .petal {
      position: absolute;
      top: -10%;
      width: 14px;
      height: 14px;
      background: rgba(232, 134, 159, 0.55);
      border-radius: 150% 0 150% 0;
      animation: fall linear infinite;
    }
    @keyframes fall {
      0% { transform: translateY(0) rotate(0deg); opacity: 0.9; }
      100% { transform: translateY(115vh) rotate(360deg); opacity: 0; }
    }

    /* Stage */
    .stage {
      position: relative;
      z-index: 2;
      width: 100%;
      max-width: 680px;
      display: none;
      flex-direction: column;
      align-items: center;
      text-align: center;
      animation: fadeIn 0.7s ease forwards;
    }
    .stage.active {
      display: flex;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(18px) scale(0.97); }
      to { opacity: 1; transform: translateY(0) scale(1); }
    }

    .date-badge {
      font-size: 0.85rem;
      letter-spacing: 2px;
      text-transform: uppercase;
      color: var(--accent-dark);
      background: rgba(255,255,255,0.8);
      padding: 6px 16px;
      border-radius: 999px;
      margin-bottom: 14px;
      border: 1px solid rgba(200,75,107,0.2);
    }

    h1.hero-title {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1.7rem, 4vw, 2.45rem);
      color: var(--accent-dark);
      margin-bottom: 10px;
      text-shadow: 0 2px 10px rgba(200,75,107,0.12);
    }

    .hint {
      font-size: 0.95rem;
      color: #6b4e52;
      margin-bottom: 28px;
    }

    /* STEP 2: Amplop 3D */
    .envelope-scene {
      perspective: 1000px;
      cursor: pointer;
    }
    .envelope-3d {
      position: relative;
      width: 300px;
      height: 200px;
      background: #e87a96;
      border-radius: 8px;
      box-shadow: 0 24px 45px rgba(158, 50, 79, 0.28);
      transform-style: preserve-3d;
      transition: transform 0.6s cubic-bezier(.25,.8,.25,1);
      animation: float 3.2s ease-in-out infinite;
    }
    .envelope-3d:hover {
      transform: rotateX(12deg) rotateY(-8deg) scale(1.04);
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px) rotateX(6deg); }
      50% { transform: translateY(-10px) rotateX(10deg); }
    }
    .envelope-flap {
      position: absolute;
      top: 0;
      left: 0;
      width: 0;
      height: 0;
      border-left: 150px solid transparent;
      border-right: 150px solid transparent;
      border-top: 112px solid #d45d7b;
      transform-origin: top;
      transition: transform 0.7s ease;
      z-index: 3;
    }
    .envelope-3d.open .envelope-flap {
      transform: rotateX(180deg);
    }
    .envelope-pocket {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 0;
      height: 0;
      border-left: 150px solid #f08da6;
      border-right: 150px solid #e67c97;
      border-bottom: 105px solid #df6f8c;
      border-radius: 0 0 8px 8px;
      z-index: 2;
    }
    .wax-seal {
      position: absolute;
      top: 86px;
      left: 50%;
      transform: translateX(-50%);
      width: 48px;
      height: 48px;
      background: radial-gradient(circle, #b02a46, #7a162b);
      border-radius: 50%;
      z-index: 4;
      display: flex;
      justify-content: center;
      align-items: center;
      color: #ffe6ea;
      font-size: 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.28);
      transition: opacity 0.4s ease;
    }
    .envelope-3d.open .wax-seal {
      opacity: 0;
    }

    /* STEP 3: Kertas Kosong */
    .blank-paper {
      width: min(92vw, 420px);
      height: 270px;
      background: var(--paper);
      border-radius: 10px;
      box-shadow: 0 20px 50px rgba(61,44,46,0.16);
      border: 1px solid #eadbc8;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      transition: transform 0.3s ease, box-shadow 0.3s ease;
      background-image: repeating-linear-gradient(
        to bottom,
        transparent,
        transparent 27px,
        rgba(212, 163, 115, 0.14) 28px
      );
    }
    .blank-paper:hover {
      transform: translateY(-6px) scale(1.02);
      box-shadow: 0 26px 55px rgba(200,75,107,0.22);
    }
    .blank-paper span {
      font-size: 0.92rem;
      color: #a38679;
      background: rgba(255,250,240,0.9);
      padding: 8px 18px;
      border-radius: 999px;
      border: 1px dashed #d4a373;
    }

    /* STEP 4: Pop Up Modal */
    .modal-overlay {
      position: fixed;
      inset: 0;
      background: rgba(45, 22, 28, 0.55);
      backdrop-filter: blur(5px);
      display: none;
      justify-content: center;
      align-items: center;
      z-index: 20;
      padding: 20px;
    }
    .modal-overlay.show {
      display: flex;
    }
    .modal-box {
      background: #fff;
      padding: 32px 28px;
      border-radius: 20px;
      max-width: 390px;
      width: 100%;
      text-align: center;
      box-shadow: 0 25px 60px rgba(0,0,0,0.25);
      animation: popIn 0.35s cubic-bezier(.18,.89,.32,1.28);
    }
    @keyframes popIn {
      from { opacity: 0; transform: scale(0.8); }
      to { opacity: 1; transform: scale(1); }
    }
    .modal-box h2 {
      font-family: 'Playfair Display', serif;
      color: var(--accent-dark);
      margin-bottom: 10px;
      font-size: 1.45rem;
    }
    .modal-note {
      font-size: 0.88rem;
      color: var(--accent);
      min-height: 22px;
      margin-bottom: 18px;
    }
    .btn-group {
      display: flex;
      gap: 12px;
      justify-content: center;
      flex-wrap: wrap;
    }

    .btn {
      padding: 12px 26px;
      border: none;
      border-radius: 999px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      transition: transform 0.2s ease, background 0.2s ease, box-shadow 0.2s ease;
    }
    .btn:active { transform: scale(0.95); }
    .btn-primary {
      background: var(--accent);
      color: #fff;
      box-shadow: 0 8px 20px rgba(200,75,107,0.3);
    }
    .btn-primary:hover {
      background: var(--accent-dark);
      transform: translateY(-2px);
    }
    .btn-secondary {
      background: #f1e3e6;
      color: #6b4e52;
    }
    .btn-secondary:hover {
      background: #e7d2d7;
    }

    /* STEP 5: Gulungan Kertas */
    .scroll-wrapper {
      width: 100%;
      max-width: 580px;
      display: flex;
      flex-direction: column;
      align-items: center;
    }
    .scroll-rod {
      width: 104%;
      height: 22px;
      background: linear-gradient(90deg, #8b5a2b, #d4a373, #8b5a2b);
      border-radius: 12px;
      box-shadow: 0 5px 12px rgba(0,0,0,0.22);
      z-index: 2;
    }
    .scroll-paper {
      width: 96%;
      background: linear-gradient(to bottom, #fdf6e3, #fffaf0 15%, #fffaf0 85%, #f5e6c8);
      border-left: 3px solid #e6d5b8;
      border-right: 3px solid #e6d5b8;
      padding: 0 28px;
      max-height: 0;
      overflow: hidden;
      transition: max-height 1.8s ease, padding 1.2s ease;
      box-shadow: inset 0 0 30px rgba(196, 155, 102, 0.16);
      text-align: left;
    }
    .scroll-paper.unroll {
      max-height: 900px;
      padding: 34px 28px;
    }
    .typed-message {
      font-family: 'Playfair Display', serif;
      font-size: 1.08rem;
      line-height: 1.85;
      color: #3d2c2e;
      white-space: pre-wrap;
      min-height: 150px;
    }
    .cursor {
      display: inline-block;
      width: 2px;
      height: 1.1em;
      background: var(--accent);
      vertical-align: text-bottom;
      animation: blink 0.7s infinite;
      margin-left: 2px;
    }
    @keyframes blink {
      0%, 50% { opacity: 1; }
      51%, 100% { opacity: 0; }
    }

    .next-btn-container {
      margin-top: 24px;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.6s ease;
    }
    .next-btn-container.visible {
      opacity: 1;
      pointer-events: auto;
    }

    /* STEP 7: Video */
    .video-card {
      background: #fff;
      padding: 16px;
      border-radius: 20px;
      box-shadow: 0 20px 50px rgba(158,50,79,0.18);
      width: 100%;
      max-width: 600px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
    }
    .video-card video,
    .video-card iframe {
      width: 100%;
      border-radius: 14px;
      background: #1a1a1a;
      display: none;
      border: none;
    }
    .video-card video {
      max-height: 62vh;
    }
    .video-card iframe {
      height: 420px;
    }
    .video-error {
      display: none;
      font-size: 0.88rem;
      color: var(--accent-dark);
      background: #fdf2f5;
      border: 1px dashed var(--accent);
      padding: 12px 16px;
      border-radius: 12px;
      width: 100%;
    }
    .fallback-picker {
      display: none;
    }

    /* STEP 8: Ending */
    .final-card {
      background: rgba(255,255,255,0.9);
      padding: 46px 32px;
      border-radius: 28px;
      box-shadow: 0 25px 60px rgba(200,75,107,0.2);
      border: 1px solid rgba(200,75,107,0.18);
      width: 100%;
    }
    .final-card h1 {
      font-family: 'Dancing Script', cursive;
      font-size: clamp(2.4rem, 6vw, 3.6rem);
      color: var(--accent-dark);
      margin-bottom: 14px;
    }
    .final-card p {
      font-size: 1.05rem;
      color: #6b4e52;
      margin-bottom: 24px;
    }
    .heart-beat {
      font-size: 3.2rem;
      display: inline-block;
      animation: heartbeat 1.2s infinite;
    }
    @keyframes heartbeat {
      0%, 100% { transform: scale(1); }
      25% { transform: scale(1.18); }
      40% { transform: scale(1); }
      60% { transform: scale(1.14); }
    }
  </style>
</head>
<body>

  <!-- Background kelopak -->
  <div class="petals" id="petals"></div>

  <!-- STEP 1 & 2: Amplop 3D -->
  <section class="stage active" id="stage-envelope">
    <div class="date-badge">22 Desember 2026</div>
    <h1 class="hero-title">Happy Mothers Day My Beloved Mom</h1>
    <p class="hint">Tekan surat 3D di bawah ini untuk membukanya ya, Ma ❤️</p>

    <div class="envelope-scene" onclick="openEnvelope()">
      <div class="envelope-3d" id="envelope3d">
        <div class="envelope-flap"></div>
        <div class="envelope-pocket"></div>
        <div class="wax-seal">❤</div>
      </div>
    </div>
  </section>

  <!-- STEP 3: Kertas Kosong -->
  <section class="stage" id="stage-blank-paper">
    <div class="date-badge">Untuk Mama Tersayang</div>
    <h1 class="hero-title">Ada sebuah surat untuk Mama</h1>
    <p class="hint">Klik kertas kosong di bawah ini untuk membaca isinya</p>

    <div class="blank-paper" onclick="showConfirmModal()">
      <span>Klik di sini ya, Ma ✉️</span>
    </div>
  </section>

  <!-- STEP 4: Pop Up Yes / No -->
  <div class="modal-overlay" id="confirmModal">
    <div class="modal-box">
      <h2>Apakah mama sayang ingin lanjut ?</h2>
      <div class="modal-note" id="modalNote"></div>
      <div class="btn-group">
        <button class="btn btn-primary" onclick="chooseYes()">Yes</button>
        <button class="btn btn-secondary" onclick="chooseNo()">No</button>
      </div>
    </div>
  </div>

  <!-- STEP 5 & 6: Gulungan Kertas + Typewriter + Next -->
  <section class="stage" id="stage-scroll">
    <div class="scroll-wrapper">
      <div class="scroll-rod"></div>
      <div class="scroll-paper" id="scrollPaper">
        <div class="typed-message"><span id="typedText"></span><span class="cursor" id="cursor"></span></div>
      </div>
      <div class="scroll-rod"></div>
    </div>

    <div class="next-btn-container" id="nextFromLetter">
      <button class="btn btn-primary" onclick="goToVideo()">Next ➔</button>
    </div>
  </section>

  <!-- STEP 7: Video Universal (Lokal MP4 maupun YouTube/Shorts) -->
  <section class="stage" id="stage-video">
    <div class="date-badge">Special Video</div>
    <h1 class="hero-title">Video Spesial Untuk Mama</h1>
    <p class="hint">Tonton sampai selesai, lalu klik Next ya, Ma</p>

    <div class="video-card">
      <video id="momVideo" controls playsinline preload="metadata"></video>
      <iframe
        id="ytVideo"
        title="Video Spesial Untuk Mama"
        allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
        allowfullscreen>
      </iframe>

      <div class="video-error" id="videoError">
        Video belum terbaca. Pastikan nama file sama persis di folder yang sama dengan <b>index.html</b>, atau pilih file videonya manual lewat tombol di bawah.
      </div>

      <label class="btn btn-secondary fallback-picker" id="manualPicker">
        Pilih File Video (.mp4)
        <input type="file" accept="video/*" id="fileInput" hidden />
      </label>
    </div>

    <div class="next-btn-container visible">
      <button class="btn btn-primary" onclick="goToEnding()">Next ➔</button>
    </div>
  </section>

  <!-- STEP 8: Ending -->
  <section class="stage" id="stage-ending">
    <div class="final-card">
      <div class="heart-beat">❤️</div>
      <h1>Selamat hari ibu, I love you so much mom.</h1>
      <p>Happy Mothers Day My Beloved Mom — 22 Desember 2026<br>With all my love, Graceland.</p>
      <button class="btn btn-secondary" onclick="location.reload()">Ulangi dari awal</button>
    </div>
  </section>

  <script>
    // =========================================================================
    // CUKUP UBAH 1 BARIS INI SAJA:
    // - Jika pakai file di komputer (1 folder dengan index.html): "video-mama.mp4"
    // - Jika pakai YouTube / YouTube Shorts: paste link-nya langsung di sini
    // =========================================================================
    const VIDEO_SOURCE = "lv_7313446259367496967_20261218144816.mp4";

    // Generate kelopak bunga
    const petalsContainer = document.getElementById('petals');
    for (let i = 0; i < 18; i++) {
      const p = document.createElement('div');
      p.className = 'petal';
      p.style.left = Math.random() * 100 + 'vw';
      p.style.animationDuration = (6 + Math.random() * 8) + 's';
      p.style.animationDelay = Math.random() * 6 + 's';
      p.style.transform = `scale(${0.6 + Math.random() * 0.9})`;
      petalsContainer.appendChild(p);
    }

    // Pesan sesuai permintaan
    const messageText = `Ma, Ini Graceland. Aku tahu mama banyak sakit hati denganku, entah karena perbuatanku atau karakterku yang senonoh. Aku ingin memperbaikinya kembali. Terima kasih ma atas dedikasi dan cinta kasih mama yang selalu memaafkan dan membantu Graceland bertumbuh sampai sekarang. Thank you maa, I love u always❤️❤️❤️. As your child mom, I wanna be love you till the end.`;

    // Web Audio API untuk suara ketik tanpa file MP3 eksternal
    let audioCtx = null;
    function initAudio() {
      if (!audioCtx) {
        audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      if (audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
    }

    function playTypeSound() {
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(520 + Math.random() * 180, audioCtx.currentTime);
      gain.gain.setValueAtTime(0.06, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.045);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + 0.05);
    }

    function switchStage(hideId, showId) {
      document.getElementById(hideId).classList.remove('active');
      document.getElementById(showId).classList.add('active');
    }

    // Step 2: Buka amplop 3D
    function openEnvelope() {
      initAudio();
      document.getElementById('envelope3d').classList.add('open');
      setTimeout(() => {
        switchStage('stage-envelope', 'stage-blank-paper');
      }, 850);
    }

    // Step 3 -> 4: Pop up
    function showConfirmModal() {
      initAudio();
      document.getElementById('modalNote').textContent = '';
      document.getElementById('confirmModal').classList.add('show');
    }

    function chooseNo() {
      document.getElementById('modalNote').textContent = 'Yakin nggak mau lanjut, Ma? Graceland sudah siapkan pesan spesial lho 🥺';
    }

    // Step 5: Pilih Yes -> gulungan kertas terbuka + typewriter
    let typingStarted = false;
    function chooseYes() {
      initAudio();
      document.getElementById('confirmModal').classList.remove('show');
      switchStage('stage-blank-paper', 'stage-scroll');

      setTimeout(() => {
        document.getElementById('scrollPaper').classList.add('unroll');
      }, 200);

      setTimeout(() => {
        if (!typingStarted) {
          typingStarted = true;
          startTyping();
        }
      }, 1500);
    }

    let charIndex = 0;
    function startTyping() {
      const target = document.getElementById('typedText');
      if (charIndex < messageText.length) {
        const ch = messageText.charAt(charIndex);
        target.textContent += ch;
        if (ch !== ' ' && ch !== '\n') {
          playTypeSound();
        }
        charIndex++;
        const delay = (ch === '.' || ch === ',') ? 220 : 52;
        setTimeout(startTyping, delay);
      } else {
        document.getElementById('cursor').style.display = 'none';
        document.getElementById('nextFromLetter').classList.add('visible');
      }
    }

    // Helper: Deteksi ID YouTube (reguler / Shorts / youtu.be)
    function extractYouTubeId(url) {
      const match = url.match(/(?:youtube\.com\/(?:watch\?v=|shorts\/|embed\/)|youtu\.be\/)([A-Za-z0-9_-]{11})/);
      return match ? match[1] : null;
    }

    // Fallback pilih file manual jika file lokal gagal dimuat
    document.getElementById('fileInput').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const vid = document.getElementById('momVideo');
      const yt = document.getElementById('ytVideo');
      yt.style.display = 'none';
      yt.src = '';
      document.getElementById('videoError').style.display = 'none';
      vid.src = URL.createObjectURL(file);
      vid.style.display = 'block';
      vid.load();
      vid.play().catch(() => {});
    });

    // Step 6 -> 7: Muat & tampilkan video sesuai sumber
    function goToVideo() {
      switchStage('stage-scroll', 'stage-video');

      const vid = document.getElementById('momVideo');
      const yt = document.getElementById('ytVideo');
      const errBox = document.getElementById('videoError');
      const picker = document.getElementById('manualPicker');

      errBox.style.display = 'none';
      picker.style.display = 'none';

      const ytId = extractYouTubeId(VIDEO_SOURCE);

      if (ytId) {
        // Sumber YouTube / YouTube Shorts
        vid.style.display = 'none';
        vid.pause();
        yt.src = `https://www.youtube.com/embed/${ytId}?rel=0&playsinline=1`;
        yt.style.display = 'block';
      } else {
        // Sumber file lokal (.mp4 / .webm / dll)
        yt.style.display = 'none';
        yt.src = '';
        vid.src = VIDEO_SOURCE;
        vid.style.display = 'block';

        vid.onerror = () => {
          errBox.style.display = 'block';
          picker.style.display = 'inline-block';
        };

        vid.load();
        vid.play().catch(() => {});
      }
    }

    // Step 7 -> 8: Stop semua video lalu masuk ke ending
    function goToEnding() {
      const vid = document.getElementById('momVideo');
      const yt = document.getElementById('ytVideo');
      vid.pause();
      yt.src = '';
      switchStage('stage-video', 'stage-ending');
    }
  </script>
</body>
</html>
