<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Vintage Floral Mixtape & Scrapbook — Templat Kosong</title>
<link href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;700&family=Playfair+Display:ital,wght@0,600;0,700;1,500&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root {
    --pink-bg: #fff0f5;
    --pink-soft: #ffe4ee;
    --pink-mid: #f9a8d4;
    --pink-deep: #db2777;
    --pink-dark: #9d174d;
    --cream: #fffdf9;
    --sage: #e8f3ee;
    --gold: #d97706;
    --ink: #3b2832;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Plus Jakarta Sans', sans-serif;
    background-color: var(--pink-bg);
    background-image:
      linear-gradient(to right, rgba(244, 114, 182, 0.14) 1px, transparent 1px),
      linear-gradient(to bottom, rgba(244, 114, 182, 0.14) 1px, transparent 1px);
    background-size: 28px 28px;
    color: var(--ink);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
  }

  .handwriting { font-family: 'Caveat', cursive; }
  .serif { font-family: 'Playfair Display', serif; }

  /* Floating Petals */
  #petal-container {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 999;
    overflow: hidden;
  }

  .petal {
    position: absolute;
    top: -40px;
    font-size: 22px;
    animation: fall linear forwards;
    opacity: 0.85;
  }

  @keyframes fall {
    0% { transform: translateY(-40px) rotate(0deg) translateX(0); opacity: 0.9; }
    50% { transform: translateY(50vh) rotate(180deg) translateX(25px); }
    100% { transform: translateY(105vh) rotate(360deg) translateX(-20px); opacity: 0; }
  }

  /* Envelope Intro Screen */
  #envelope-screen {
    position: fixed;
    inset: 0;
    background: radial-gradient(circle at center, #fff5f8 0%, #ffd6e7 100%);
    z-index: 500;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    padding: 20px;
    transition: opacity 0.8s ease, transform 0.8s ease;
  }

  #envelope-screen.opened {
    opacity: 0;
    transform: scale(1.08);
    pointer-events: none;
  }

  .envelope-wrapper {
    position: relative;
    width: 340px;
    max-width: 92vw;
    height: 230px;
    background: linear-gradient(145deg, #fff9fb, #ffe2ed);
    border: 2.5px solid #f472b6;
    border-radius: 18px;
    box-shadow: 0 20px 45px rgba(219, 39, 119, 0.2);
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: transform 0.3s ease;
  }

  .envelope-wrapper:hover { transform: translateY(-6px) scale(1.02); }

  .envelope-flap {
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 115px;
    background: linear-gradient(180deg, #fbcfe8, #f9a8d4);
    clip-path: polygon(0 0, 50% 85%, 100% 0);
    border-radius: 16px 16px 0 0;
  }

  .wax-seal {
    width: 64px; height: 64px;
    background: radial-gradient(circle, #ec4899, #be185d);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 28px;
    color: white;
    box-shadow: 0 6px 16px rgba(190, 24, 93, 0.4);
    border: 3px dashed #fbcfe8;
    z-index: 2;
    margin-top: 24px;
    animation: pulse 2s infinite;
  }

  @keyframes pulse {
    0%, 100% { transform: scale(1); }
    50% { transform: scale(1.08); }
  }

  /* Top Toolbar */
  .top-bar {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(255, 240, 245, 0.88);
    backdrop-filter: blur(10px);
    border-bottom: 1.5px dashed #f472b6;
    padding: 10px 18px;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
    justify-content: space-between;
  }

  .btn {
    background: white;
    border: 1.5px solid #f472b6;
    color: var(--pink-dark);
    padding: 7px 14px;
    border-radius: 999px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    display: inline-flex;
    align-items: center;
    gap: 6px;
    box-shadow: 0 2px 6px rgba(244, 114, 182, 0.15);
  }

  .btn:hover, .btn.active {
    background: var(--pink-deep);
    color: white;
    border-color: var(--pink-deep);
  }

  /* Sticker Stamp Bar */
  #sticker-bar {
    display: none;
    background: #fff8fb;
    border-bottom: 1.5px solid #fbcfe8;
    padding: 10px 16px;
    text-align: center;
    gap: 8px;
    flex-wrap: wrap;
    justify-content: center;
  }

  #sticker-bar.show { display: flex; }

  .placed-sticker {
    position: absolute;
    font-size: 32px;
    cursor: pointer;
    user-select: none;
    z-index: 45;
    filter: drop-shadow(0 3px 5px rgba(0,0,0,0.12));
    transition: transform 0.2s;
  }
  .placed-sticker:hover { transform: scale(1.2) rotate(8deg); }

  /* Main Container */
  .container {
    max-width: 960px;
    margin: 28px auto 90px;
    padding: 0 16px;
    position: relative;
  }

  .scrap-card {
    background: var(--cream);
    border: 2px solid #f9a8d4;
    border-radius: 24px;
    padding: 28px;
    box-shadow: 0 12px 30px rgba(219, 39, 119, 0.1);
    position: relative;
    margin-bottom: 32px;
  }

  .washi-tape {
    position: absolute;
    top: -13px;
    left: 50%;
    transform: translateX(-50%) rotate(-2deg);
    width: 130px;
    height: 26px;
    background: rgba(244, 114, 182, 0.45);
    border-left: 2px dotted rgba(255,255,255,0.7);
    border-right: 2px dotted rgba(255,255,255,0.7);
  }

  /* Cassette Player */
  .cassette-box {
    background: linear-gradient(135deg, #ffe4ee, #fbcfe8);
    border: 2.5px solid #ec4899;
    border-radius: 20px;
    padding: 20px;
    max-width: 540px;
    margin: 0 auto 22px;
    box-shadow: 0 8px 20px rgba(236, 72, 153, 0.18);
  }

  .cassette-window {
    background: #3b2832;
    border-radius: 12px;
    padding: 12px 24px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin: 12px 0;
    color: #fbcfe8;
  }

  .reel {
    width: 44px; height: 44px;
    border: 4px dashed #f9a8d4;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 16px;
  }

  .spinning { animation: spin 3s linear infinite; }
  @keyframes spin { 100% { transform: rotate(360deg); } }

  .song-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: white;
    padding: 10px 14px;
    border-radius: 12px;
    margin-bottom: 8px;
    border: 1.5px solid #fbcfe8;
    cursor: pointer;
    transition: 0.2s;
  }
  .song-item:hover, .song-item.active {
    background: #fdf2f8;
    border-color: #ec4899;
  }

  /* Floral Divider */
  .floral-divider {
    text-align: center;
    margin: 24px 0;
    font-size: 20px;
    letter-spacing: 8px;
    color: var(--pink-deep);
  }

  /* Polaroid Grid */
  .polaroid-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(210px, 1fr));
    gap: 22px;
    margin-top: 18px;
  }

  .polaroid {
    background: white;
    padding: 12px 12px 20px;
    border-radius: 6px;
    box-shadow: 0 8px 20px rgba(0,0,0,0.08);
    border: 1px solid #fce7f3;
    transform: rotate(var(--rot, -1.5deg));
    transition: transform 0.25s;
    position: relative;
  }
  .polaroid:hover { transform: scale(1.03) rotate(0deg); z-index: 5; }

  .polaroid-img {
    width: 100%;
    height: 185px;
    background: #fdf2f8;
    border-radius: 4px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    overflow: hidden;
    cursor: pointer;
    position: relative;
    border: 1.5px dashed #f9a8d4;
  }
  .polaroid-img img { width: 100%; height: 100%; object-fit: cover; }

  /* Boarding Pass */
  .ticket {
    background: linear-gradient(90deg, #fff5f8 72%, #ffe4ee 72%);
    border: 2px dashed #ec4899;
    border-radius: 18px;
    padding: 20px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
  }

  /* Sticky Notes */
  .notes-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
    gap: 16px;
    margin-top: 16px;
  }

  .sticky-note {
    padding: 18px;
    padding-top: 28px;
    border-radius: 4px 18px 18px 18px;
    box-shadow: 0 6px 14px rgba(0,0,0,0.06);
    position: relative;
    transition: transform 0.2s;
  }

  .sticky-note:hover {
    transform: translateY(-2px);
  }

  .delete-note-btn {
    position: absolute;
    top: 8px;
    right: 8px;
    width: 26px;
    height: 26px;
    border-radius: 50%;
    border: 1.5px solid #ec4899;
    background: #ffffff;
    color: var(--pink-deep);
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
    display: flex;
    align-items: center;
    justify-content: center;
    box-shadow: 0 2px 5px rgba(219, 39, 119, 0.2);
    transition: all 0.2s;
    z-index: 10;
  }

  .delete-note-btn:hover {
    background: var(--pink-deep);
    color: white;
    transform: scale(1.12);
  }

  /* Floating Surprise Drawer Button */
  .surprise-btn {
    position: fixed;
    bottom: 20px;
    left: 20px;
    z-index: 150;
    background: linear-gradient(135deg, #ec4899, #db2777);
    color: white;
    border: 2px solid white;
    padding: 12px 20px;
    border-radius: 999px;
    font-weight: 700;
    cursor: pointer;
    box-shadow: 0 8px 22px rgba(219, 39, 119, 0.35);
    animation: bounce 2.5s infinite;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-5px); }
  }

  /* Modal */
  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(59, 40, 50, 0.55);
    backdrop-filter: blur(4px);
    z-index: 300;
    display: none;
    align-items: center;
    justify-content: center;
    padding: 16px;
  }
  .modal-backdrop.open { display: flex; }

  .modal-box {
    background: var(--cream);
    border: 2.5px solid #f472b6;
    border-radius: 24px;
    max-width: 560px;
    width: 100%;
    max-height: 88vh;
    overflow-y: auto;
    padding: 24px;
    position: relative;
  }

  .tab-row {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 16px;
    border-bottom: 1.5px solid #fbcfe8;
    padding-bottom: 10px;
  }

  .tab-panel { display: none; }
  .tab-panel.active { display: block; }

  /* Editable Blank Fields */
  .editable {
    min-height: 1.4em;
    min-width: 120px;
    border: 1.5px dashed #f9a8d4;
    background: #fff9fb;
    border-radius: 8px;
    padding: 6px 10px;
    cursor: text;
    transition: border-color 0.2s, background 0.2s;
  }

  .editable:empty::before {
    content: attr(data-placeholder);
    color: #d896b4;
    font-style: italic;
    pointer-events: none;
  }

  .editable:focus {
    outline: none;
    border: 2px solid #ec4899;
    background: #ffffff;
  }

  .character-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: #fff0f6;
    border: 1.5px solid #f472b6;
    padding: 4px 12px;
    border-radius: 999px;
    font-size: 12px;
    font-weight: 600;
    color: var(--pink-dark);
  }
</style>
</head>
<body>

<div id="petal-container"></div>

<!-- Envelope Opening Screen -->
<div id="envelope-screen">
  <div style="text-align:center; margin-bottom:18px;">
    <span class="character-badge">🕸️ 🎀 🌸</span>
  </div>
  <div class="envelope-wrapper" onclick="openEnvelope()">
    <div class="envelope-flap"></div>
    <div style="position:absolute; top:14px; left:16px; font-size:26px;">🌷</div>
    <div style="position:absolute; top:14px; right:16px; font-size:26px;">🌹</div>
    <div class="wax-seal">💌</div>
    <p class="handwriting" style="font-size:24px; color:var(--pink-dark); margin-top:12px; font-weight:700;">Tap to open ✨</p>
    <div style="position:absolute; bottom:12px; left:16px; font-size:22px;">🕸️💖</div>
    <div style="position:absolute; bottom:12px; right:16px; font-size:22px;">🎀🌸</div>
  </div>
</div>

<!-- Top Navigation Bar -->
<div class="top-bar">
  <div style="display:flex; align-items:center; gap:8px;">
    <span style="font-size:20px;">🌸</span>
    <strong class="serif" style="color:var(--pink-dark);">Scrapbook</strong>
  </div>
  <div style="display:flex; flex-wrap:wrap; gap:8px;">
    <button class="btn" onclick="showerPetals()">🌸 Tabur Bunga</button>
    <button class="btn" id="sticker-toggle" onclick="toggleStickerBar()">🎀 Cop Pelekat</button>
  </div>
</div>

<!-- Sticker Stamp Bar -->
<div id="sticker-bar">
  <span style="font-size:13px; font-weight:600; color:var(--pink-dark);">Pilih &amp; klik di mana-mana ruang buku skrap:</span>
  <button class="btn" onclick="selectSticker('🕸️')">🕸️ Spider-Gwen</button>
  <button class="btn" onclick="selectSticker('🎀')">🎀 Hello Kitty</button>
  <button class="btn" onclick="selectSticker('⚜️')">⚜️ Lily</button>
  <button class="btn" onclick="selectSticker('🌷')">🌷 Tulip</button>
  <button class="btn" onclick="selectSticker('🌹')">🌹 Rose</button>
  <button class="btn" onclick="selectSticker('🌸')">🌸 Sakura</button>
  <button class="btn" onclick="selectSticker('🌼')">🌼 Daisy</button>
  <button class="btn" onclick="selectSticker('💐')">💐 Jambangan</button>
  <button class="btn" onclick="clearStickerSelection()">❌ Batal</button>
</div>

<!-- Main Scrapbook Area -->
<div class="container" id="scrapbook-canvas" onclick="placeSticker(event)">

  <!-- 1. Vintage Mixtape & Liner Note Card -->
  <div class="scrap-card">
    <div class="washi-tape"></div>
    <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:14px;">
      <span class="character-badge">🕸️</span>
      <span style="font-size:20px;">🌷 🌹 🌸 🌼</span>
      <span class="character-badge">🎀</span>
    </div>

    <div style="text-align:center; margin-bottom:20px; display:flex; flex-direction:column; gap:10px; align-items:center;">
      <p class="handwriting editable" contenteditable="true" data-placeholder="Tulis nama penerima..." style="font-size:24px; color:var(--pink-deep); width:80%; max-width:420px;"></p>
      <h1 class="serif editable" contenteditable="true" data-placeholder="Tulis tajuk utama di sini..." style="font-size:30px; color:var(--pink-dark); width:95%;"></h1>
    </div>

    <!-- Cassette Box -->
    <div class="cassette-box">
      <div style="display:flex; justify-content:space-between; align-items:center; gap:8px;">
        <span class="handwriting editable" contenteditable="true" data-placeholder="Tajuk kaset..." style="font-size:22px; font-weight:700; color:var(--pink-dark); flex:1;"></span>
        <span style="font-size:12px; background:white; padding:3px 10px; border-radius:999px; font-weight:700; color:var(--pink-deep);">SIDE A</span>
      </div>

      <div class="cassette-window">
        <div class="reel" id="reel-left">🌸</div>
        <div style="text-align:center; flex:1; padding:0 10px;">
          <div id="now-playing-title" contenteditable="true" data-placeholder="Tajuk lagu..." style="font-weight:700; font-size:14px; color:white; border:1px dashed rgba(249,168,212,0.5); border-radius:6px; padding:2px 6px;"></div>
          <div id="now-playing-sub" contenteditable="true" data-placeholder="Nama penyanyi / nota..." style="font-size:11px; color:#f9a8d4; margin-top:4px;"></div>
        </div>
        <div class="reel" id="reel-right">🎀</div>
      </div>

      <!-- Audio Controls -->
      <div style="display:flex; flex-wrap:wrap; gap:8px; justify-content:center; margin-bottom:12px;">
        <button class="btn" id="play-pause-btn" onclick="toggleAudio()">▶️ Mainkan</button>
        <label class="btn" style="cursor:pointer;">
          ➕ Muat Naik Lagu (MP3)
          <input type="file" accept="audio/*" style="display:none;" onchange="addManualAudio(event)">
        </label>
        <button class="btn" onclick="addYouTubePrompt()">🔗 Pautan YouTube</button>
      </div>

      <audio id="audio-player" style="width:100%; height:34px; margin-bottom:10px;" controls></audio>
      <div id="yt-embed-container" style="display:none; margin-bottom:10px; border-radius:12px; overflow:hidden;"></div>

      <!-- Playlist -->
      <div id="playlist-box"></div>
    </div>

    <!-- Liner Note -->
    <div style="background:#fff7fa; border:1.5px dashed #f472b6; border-radius:16px; padding:20px; position:relative;">
      <div style="font-size:11px; letter-spacing:2px; font-weight:700; color:var(--pink-deep); margin-bottom:8px;">📝 LINER NOTE</div>
      <div class="editable" contenteditable="true" data-placeholder="Tulis isi surat atau ucapan panjang anda di sini..." style="line-height:1.75; font-size:15px; min-height:110px;"></div>
      <div style="display:flex; justify-content:flex-end; margin-top:12px;">
        <p class="handwriting editable" contenteditable="true" data-placeholder="Nama pengirim..." style="font-size:24px; color:var(--pink-dark); text-align:right; min-width:220px;"></p>
      </div>
    </div>
  </div>

  <div class="floral-divider">🌷 ✿ 🌹 ✿ 🌸 ✿ 🌼 ✿ 🌷</div>

  <!-- 2. Polaroid Photo Wall -->
  <div class="scrap-card">
    <div class="washi-tape" style="background:rgba(167, 243, 208, 0.6);"></div>
    <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:10px;">
      <h2 class="serif" style="color:var(--pink-dark);">📸 Polaroid</h2>
      <label class="btn" style="cursor:pointer;">
        ＋ Tambah Gambar
        <input type="file" accept="image/*" multiple style="display:none;" onchange="addMorePolaroids(event)">
      </label>
    </div>

    <div class="polaroid-grid" id="polaroid-grid">
      <div class="polaroid" style="--rot:-2deg;">
        <div class="polaroid-img" onclick="triggerSinglePhoto(this)">
          <span style="font-size:34px;">📷🌸</span>
          <input type="file" accept="image/*" style="display:none;" onchange="previewSinglePhoto(event, this)">
        </div>
        <p class="handwriting editable" contenteditable="true" data-placeholder="Kapsyen gambar..." style="font-size:21px; text-align:center; margin-top:10px;"></p>
      </div>

      <div class="polaroid" style="--rot:1.8deg;">
        <div class="polaroid-img" onclick="triggerSinglePhoto(this)">
          <span style="font-size:34px;">🌷🎀</span>
          <input type="file" accept="image/*" style="display:none;" onchange="previewSinglePhoto(event, this)">
        </div>
        <p class="handwriting editable" contenteditable="true" data-placeholder="Kapsyen gambar..." style="font-size:21px; text-align:center; margin-top:10px;"></p>
      </div>

      <div class="polaroid" style="--rot:-1.2deg;">
        <div class="polaroid-img" onclick="triggerSinglePhoto(this)">
          <span style="font-size:34px;">🕸️🌹</span>
          <input type="file" accept="image/*" style="display:none;" onchange="previewSinglePhoto(event, this)">
        </div>
        <p class="handwriting editable" contenteditable="true" data-placeholder="Kapsyen gambar..." style="font-size:21px; text-align:center; margin-top:10px;"></p>
      </div>
    </div>
  </div>

  <div class="floral-divider">🌹 ❀ 🌷 ❀ 💐 ❀ 🌸 ❀ 🌹</div>

  <!-- 3. Boarding Pass / Golden Ticket -->
  <div class="scrap-card">
    <h2 class="serif" style="color:var(--pink-dark); margin-bottom:14px;">🎫 Tiket</h2>
    <div class="ticket">
      <div style="flex:1; min-width:220px; display:flex; flex-direction:column; gap:8px;">
        <h3 class="serif editable" contenteditable="true" data-placeholder="Tajuk tiket / destinasi..." style="font-size:22px; color:var(--pink-dark);"></h3>
        <p class="editable" contenteditable="true" data-placeholder="Butiran perjalanan / tarikh..." style="font-size:13px;"></p>
      </div>
      <div style="text-align:right; display:flex; flex-direction:column; gap:6px; align-items:flex-end;">
        <div style="font-size:26px;">✈️🌸🎀</div>
        <strong class="handwriting editable" contenteditable="true" data-placeholder="Nota tiket..." style="font-size:22px; color:var(--pink-dark);"></strong>
      </div>
    </div>
  </div>

  <!-- 4. Sticky Notes Wish Board -->
  <div class="scrap-card">
    <div style="display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:8px; margin-bottom:14px;">
      <h2 class="serif" style="color:var(--pink-dark);">💌 Papan Nota</h2>
      <button class="btn" id="clear-notes-btn" onclick="clearAllNotes()" style="display:none; font-size:12px;">🗑️ Padam Semua Nota</button>
    </div>

    <div style="display:flex; flex-wrap:wrap; gap:8px; margin-bottom:18px; background:#fff5f8; padding:12px; border-radius:14px; border:1px solid #fbcfe8;">
      <input type="text" id="wish-name" placeholder="Nama..." style="padding:8px 12px; border-radius:10px; border:1.5px solid #f9a8d4; flex:1; min-width:130px;">
      <select id="wish-badge" style="padding:8px 10px; border-radius:10px; border:1.5px solid #f9a8d4; background:white;">
        <option value="🌷">🌷 Tulip</option>
        <option value="🌹">🌹 Rose</option>
        <option value="⚜️">⚜️ Lily</option>
        <option value="🕸️">🕸️ Spider-Gwen</option>
        <option value="🎀">🎀 Hello Kitty</option>
      </select>
      <input type="text" id="wish-text" placeholder="Tulis nota..." style="padding:8px 12px; border-radius:10px; border:1.5px solid #f9a8d4; flex:2; min-width:200px;">
      <button class="btn" onclick="addWishNote()">＋ Tampal Nota</button>
    </div>

    <div class="notes-grid" id="notes-grid"></div>
  </div>
</div>

<!-- Floating Surprise Drawer Trigger -->
<button class="surprise-btn" onclick="openSurpriseModal()">There's more here ✨</button>

<!-- Surprise Drawer Modal (4 Tabs: Bunga, Ikon, Video, Rahsia) -->
<div class="modal-backdrop" id="surprise-modal" onclick="closeSurpriseModal(event)">
  <div class="modal-box" onclick="event.stopPropagation()">
    <div style="display:flex; justify-content:space-between; align-items:center; margin-bottom:12px;">
      <h3 class="serif" style="color:var(--pink-dark);">🎁 Kotak Kejutan</h3>
      <button class="btn" onclick="document.getElementById('surprise-modal').classList.remove('open')">✕ Tutup</button>
    </div>

    <div class="tab-row">
      <button class="btn active" onclick="switchTab('tab-bunga', this)">💐 Bunga</button>
      <button class="btn" onclick="switchTab('tab-ikon', this)">🎀 Ikon</button>
      <button class="btn" onclick="switchTab('tab-video', this)">🎬 Video</button>
      <button class="btn" onclick="switchTab('tab-rahsia', this)">💌 Rahsia</button>
    </div>

    <!-- Tab 1: Bouquet -->
    <div id="tab-bunga" class="tab-panel active">
      <div style="display:grid; grid-template-columns:repeat(3, 1fr); gap:10px; text-align:center;">
        <div style="background:#fff0f6; padding:14px; border-radius:14px; cursor:pointer; border:1.5px solid #f9a8d4;" onclick="showerPetals()">
          <div style="font-size:32px;">⚜️</div>
          <strong>Lily</strong>
        </div>
        <div style="background:#fff0f6; padding:14px; border-radius:14px; cursor:pointer; border:1.5px solid #f9a8d4;" onclick="showerPetals()">
          <div style="font-size:32px;">🌷</div>
          <strong>Tulip</strong>
        </div>
        <div style="background:#fff0f6; padding:14px; border-radius:14px; cursor:pointer; border:1.5px solid #f9a8d4;" onclick="showerPetals()">
          <div style="font-size:32px;">🌹</div>
          <strong>Rose</strong>
        </div>
      </div>
      <div class="editable" contenteditable="true" data-placeholder="Tulis makna atau nota bunga di sini..." style="margin-top:14px; padding:12px; background:#fdf2f8; border-radius:12px; font-size:14px; color:var(--pink-dark); text-align:center;"></div>
    </div>

    <!-- Tab 2: Spider-Gwen & Hello Kitty -->
    <div id="tab-ikon" class="tab-panel">
      <div style="display:grid; gap:12px;">
        <div style="background:#fdf2f8; border:1.5px solid #f472b6; border-radius:16px; padding:14px;">
          <strong style="color:var(--pink-dark);">🕸️ Spider-Gwen</strong>
          <div class="editable" contenteditable="true" data-placeholder="Tulis nota Spider-Gwen di sini..." style="font-size:13px; margin-top:6px;"></div>
        </div>
        <div style="background:#fff5f7; border:1.5px solid #f472b6; border-radius:16px; padding:14px;">
          <strong style="color:var(--pink-dark);">🎀 Hello Kitty</strong>
          <div class="editable" contenteditable="true" data-placeholder="Tulis nota Hello Kitty di sini..." style="font-size:13px; margin-top:6px;"></div>
        </div>
      </div>
    </div>

    <!-- Tab 3: Mini Video TV -->
    <div id="tab-video" class="tab-panel">
      <label class="btn" style="cursor:pointer; margin-bottom:12px;">
        📹 Pilih Fail Video
        <input type="file" accept="video/*" style="display:none;" onchange="loadMiniVideo(event)">
      </label>
      <video id="mini-tv-video" controls style="width:100%; border-radius:14px; background:#1f161b; max-height:240px;"></video>
    </div>

    <!-- Tab 4: Secret Letter -->
    <div id="tab-rahsia" class="tab-panel">
      <div style="background:#fff9fb; border:2px dashed #ec4899; border-radius:16px; padding:18px; text-align:center;">
        <div style="font-size:34px; margin-bottom:8px;">💌</div>
        <div class="handwriting editable" contenteditable="true" data-placeholder="Tulis nota rahsia anda di sini..." style="font-size:23px; line-height:1.5; min-height:90px;"></div>
      </div>
    </div>
  </div>
</div>

<script>
  let activeSticker = null;
  const audioPlayer = document.getElementById('audio-player');
  const reelL = document.getElementById('reel-left');
  const reelR = document.getElementById('reel-right');

  function openEnvelope() {
    document.getElementById('envelope-screen').classList.add('opened');
    showerPetals();
  }

  function showerPetals() {
    const container = document.getElementById('petal-container');
    const symbols = ['🌸', '🌷', '🌹', '💮', '🎀', '✨'];
    for (let i = 0; i < 26; i++) {
      const p = document.createElement('div');
      p.className = 'petal';
      p.textContent = symbols[Math.floor(Math.random() * symbols.length)];
      p.style.left = Math.random() * 100 + 'vw';
      p.style.animationDuration = (3 + Math.random() * 3) + 's';
      p.style.fontSize = (18 + Math.random() * 14) + 'px';
      container.appendChild(p);
      setTimeout(() => p.remove(), 6200);
    }
  }

  function toggleStickerBar() {
    document.getElementById('sticker-bar').classList.toggle('show');
  }

  function selectSticker(emoji) {
    activeSticker = emoji;
  }

  function clearStickerSelection() {
    activeSticker = null;
  }

  function placeSticker(e) {
    if (!activeSticker) return;
    const rect = document.getElementById('scrapbook-canvas').getBoundingClientRect();
    const s = document.createElement('div');
    s.className = 'placed-sticker';
    s.textContent = activeSticker;
    s.style.left = (e.clientX - rect.left - 16) + 'px';
    s.style.top = (e.clientY - rect.top - 16) + 'px';
    s.title = 'Klik untuk padam pelekat';
    s.onclick = function(ev) {
      ev.stopPropagation();
      s.remove();
    };
    document.getElementById('scrapbook-canvas').appendChild(s);
  }

  // Audio & Playlist
  audioPlayer.addEventListener('play', () => {
    reelL.classList.add('spinning');
    reelR.classList.add('spinning');
    document.getElementById('play-pause-btn').textContent = '⏸️ Jeda';
  });

  audioPlayer.addEventListener('pause', () => {
    reelL.classList.remove('spinning');
    reelR.classList.remove('spinning');
    document.getElementById('play-pause-btn').textContent = '▶️ Mainkan';
  });

  function toggleAudio() {
    if (!audioPlayer.src) {
      alert('Sila muat naik fail MP3 lagu atau masukkan pautan YouTube terlebih dahulu.');
      return;
    }
    if (audioPlayer.paused) audioPlayer.play();
    else audioPlayer.pause();
  }

  function addManualAudio(e) {
    const file = e.target.files[0];
    if (!file) return;
    const url = URL.createObjectURL(file);
    const cleanName = file.name.replace(/\.[^/.]+$/, "");
    audioPlayer.src = url;
    audioPlayer.play();
    document.getElementById('now-playing-title').textContent = cleanName;

    const item = document.createElement('div');
    item.className = 'song-item active';
    item.innerHTML = `<span>🎵 <strong>${cleanName}</strong></span><span style="font-size:12px; color:var(--pink-deep);">MP3</span>`;
    item.onclick = () => {
      audioPlayer.src = url;
      audioPlayer.play();
      document.getElementById('now-playing-title').textContent = cleanName;
    };
    document.getElementById('playlist-box').appendChild(item);
  }

  function addYouTubePrompt() {
    const link = prompt('Tampal pautan YouTube:');
    if (!link) return;
    const match = link.match(/(?:v=|youtu\.be\/)([a-zA-Z0-9_-]{11})/);
    if (!match) {
      alert('Pautan YouTube tidak sah.');
      return;
    }
    const videoId = match[1];
    const container = document.getElementById('yt-embed-container');
    container.style.display = 'block';
    container.innerHTML = `<iframe width="100%" height="180" src="https://www.youtube.com/embed/${videoId}?autoplay=1" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>`;
  }

  // Polaroid Photos
  function triggerSinglePhoto(box) {
    const input = box.querySelector('input[type="file"]');
    if (input) input.click();
  }

  function previewSinglePhoto(e, input) {
    const file = e.target.files[0];
    if (!file) return;
    const url = URL.createObjectURL(file);
    const box = input.parentElement;
    box.innerHTML = `<img src="${url}" alt=""><input type="file" accept="image/*" style="display:none;" onchange="previewSinglePhoto(event, this)">`;
  }

  function addMorePolaroids(e) {
    const files = Array.from(e.target.files);
    const grid = document.getElementById('polaroid-grid');
    files.forEach((file, idx) => {
      const url = URL.createObjectURL(file);
      const rot = (idx % 2 === 0 ? -1.8 : 1.8) + 'deg';
      const card = document.createElement('div');
      card.className = 'polaroid';
      card.style.setProperty('--rot', rot);
      card.innerHTML = `
        <div class="polaroid-img" onclick="triggerSinglePhoto(this)">
          <img src="${url}" alt="">
          <input type="file" accept="image/*" style="display:none;" onchange="previewSinglePhoto(event, this)">
        </div>
        <p class="handwriting editable" contenteditable="true" data-placeholder="Kapsyen gambar..." style="font-size:21px; text-align:center; margin-top:10px;"></p>
      `;
      grid.appendChild(card);
    });
  }

  // Sticky Notes with LocalStorage & Delete Function
  function saveNotesToStorage() {
    const notes = [];
    document.querySelectorAll('#notes-grid .sticky-note').forEach(note => {
      notes.push({
        bg: note.style.background,
        header: note.querySelector('.note-header').textContent,
        text: note.querySelector('.note-body').textContent
      });
    });
    localStorage.setItem('scrapbook_notes_v1', JSON.stringify(notes));
    updateClearNotesButton();
  }

  function updateClearNotesButton() {
    const grid = document.getElementById('notes-grid');
    const clearBtn = document.getElementById('clear-notes-btn');
    clearBtn.style.display = grid.children.length > 0 ? 'inline-flex' : 'none';
  }

  function createNoteElement(headerText, bodyText, bg) {
    const note = document.createElement('div');
    note.className = 'sticky-note';
    note.style.background = bg;

    const delBtn = document.createElement('button');
    delBtn.type = 'button';
    delBtn.className = 'delete-note-btn';
    delBtn.title = 'Padam nota ini';
    delBtn.textContent = '✕';
    delBtn.addEventListener('click', function(e) {
      e.stopPropagation();
      note.remove();
      saveNotesToStorage();
    });

    const header = document.createElement('div');
    header.className = 'note-header';
    header.style.cssText = 'font-size:12px; font-weight:700; color:var(--pink-deep); margin-bottom:6px; padding-right:24px;';
    header.textContent = headerText;

    const body = document.createElement('p');
    body.className = 'handwriting note-body';
    body.style.fontSize = '22px';
    body.contentEditable = 'true';
    body.textContent = bodyText;
    body.addEventListener('input', saveNotesToStorage);

    note.appendChild(delBtn);
    note.appendChild(header);
    note.appendChild(body);
    return note;
  }

  function loadSavedNotes() {
    const raw = localStorage.getItem('scrapbook_notes_v1');
    if (!raw) return;
    try {
      const notes = JSON.parse(raw);
      const grid = document.getElementById('notes-grid');
      grid.innerHTML = '';
      notes.forEach(n => {
        grid.appendChild(createNoteElement(n.header, n.text, n.bg));
      });
      updateClearNotesButton();
    } catch (e) {}
  }

  function clearAllNotes() {
    const grid = document.getElementById('notes-grid');
    grid.innerHTML = '';
    localStorage.removeItem('scrapbook_notes_v1');
    updateClearNotesButton();
  }

  function addWishNote() {
    const name = document.getElementById('wish-name').value.trim();
    const badge = document.getElementById('wish-badge').value;
    const text = document.getElementById('wish-text').value.trim();
    if (!text && !name) return;

    const colors = ['#ffe4ee', '#fef3c7', '#e8f3ee', '#f3e8ff'];
    const bg = colors[Math.floor(Math.random() * colors.length)];
    const headerText = `${badge} ${name}`.trim();

    const note = createNoteElement(headerText, text, bg);
    document.getElementById('notes-grid').prepend(note);
    document.getElementById('wish-name').value = '';
    document.getElementById('wish-text').value = '';
    saveNotesToStorage();
    showerPetals();
  }

  // Allow Enter key to add note
  document.getElementById('wish-text').addEventListener('keypress', function(e) {
    if (e.key === 'Enter') {
      e.preventDefault();
      addWishNote();
    }
  });

  // Surprise Modal
  function openSurpriseModal() {
    document.getElementById('surprise-modal').classList.add('open');
  }

  function closeSurpriseModal(e) {
    if (e.target.id === 'surprise-modal') {
      e.target.classList.remove('open');
    }
  }

  function switchTab(tabId, btn) {
    document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
    document.querySelectorAll('.tab-row .btn').forEach(b => b.classList.remove('active'));
    document.getElementById(tabId).classList.add('active');
    btn.classList.add('active');
  }

  function loadMiniVideo(e) {
    const file = e.target.files[0];
    if (!file) return;
    const vid = document.getElementById('mini-tv-video');
    vid.src = URL.createObjectURL(file);
    vid.play();
  }

  // Initialize saved notes on page load
  loadSavedNotes();
</script>
</body>
</html>
