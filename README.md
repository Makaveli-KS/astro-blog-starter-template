---
---
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#050505" />
  <title>AlostroSportif FM — Live</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      background: #050505;
      color: white;
      font-family: Arial, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    main { width: 100%; max-width: 850px; text-align: center; }
    h1 { color: #39ff14; font-size: clamp(2rem, 7vw, 4rem); margin: 10px 0; }
    .slogan { color: #00bfff; font-size: 1.1rem; margin-bottom: 28px; }
    .player {
      width: 100%;
      aspect-ratio: 16 / 9;
      border: 2px solid #39ff14;
      border-radius: 14px;
      overflow: hidden;
      background: #111;
    }
    iframe { width: 100%; height: 100%; border: 0; }
    .note { color: #bbb; margin-top: 18px; font-size: .9rem; }
  </style>
</head>
<body>
  <main>
    <h1>ALOSTROSPORTIF FM</h1>
    <div class="slogan">I Am Here. Ke mo.</div>
    <div class="player">
      <iframe
        src="https://customer-jkx4wmw913oto2qv.cloudflarestream.com/77b7f1ee4ffc0e1c01346e370f4043a7/iframe"
        allow="accelerometer; gyroscope; autoplay; encrypted-media; picture-in-picture;"
        allowfullscreen
        title="AlostroSportif FM Live Stream">
      </iframe>
    </div>
    <p class="note">Official AlostroSportif FM listener stream.</p>
  </main>
</body>
</html>
