# tylliam.github.io
Anniversaire Papa Cha
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anniversaire surprise de Papa Cha</title>
  <style>
    :root {
      --bg: #fdf7f2;
      --card: #ffffff;
      --accent: #b85c38;
      --accent-soft: #fff3eb;
      --text: #333333;
      --shadow: 0 10px 30px rgba(0, 0, 0, 0.08);
    }

    * {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      background: linear-gradient(180deg, #fdf7f2 0%, #fffaf7 100%);
      color: var(--text);
      overflow-x: hidden;
    }

    .hero {
      padding: 56px 20px 24px;
      text-align: center;
    }

    .hero h1 {
      margin: 0 0 12px;
      color: var(--accent);
      font-size: clamp(2rem, 5vw, 3.2rem);
    }

    .hero p {
      max-width: 760px;
      margin: 0 auto;
      font-size: 1.05rem;
      line-height: 1.7;
    }

    .container {
      max-width: 960px;
      margin: 0 auto 48px;
      padding: 0 20px;
    }

    .card {
      background: var(--card);
      border-radius: 20px;
      box-shadow: var(--shadow);
      padding: 28px;
      margin-bottom: 24px;
    }

    h2 {
      color: var(--accent);
      margin-top: 0;
      margin-bottom: 16px;
    }

    p {
      line-height: 1.7;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 14px;
      margin-top: 18px;
    }

    .info-item {
      background: var(--accent-soft);
      padding: 16px;
      border-radius: 14px;
    }

    .info-item strong {
      display: block;
      color: var(--accent);
      margin-bottom: 6px;
    }

    .countdown {
      display: grid;
      grid-template-columns: repeat(4, minmax(90px, 1fr));
      gap: 14px;
      margin-top: 18px;
    }

    .countdown-box {
      background: linear-gradient(180deg, #fff8f3 0%, #fff1e7 100%);
      border: 1px solid #f3d9c9;
      border-radius: 18px;
      text-align: center;
      padding: 18px 10px;
    }

    .countdown-number {
      font-size: clamp(1.8rem, 4vw, 2.6rem);
      font-weight: 700;
      color: var(--accent);
      line-height: 1.1;
    }

    .countdown-label {
      margin-top: 6px;
      font-size: 0.95rem;
    }

    .countdown-message {
      margin-top: 14px;
      font-weight: bold;
      color: var(--accent);
      text-align: center;
    }

    iframe {
      width: 100%;
      border: none;
      border-radius: 16px;
    }

    .map-frame {
      min-height: 360px;
    }

    .form-frame {
      min-height: 900px;
    }

    .cta-row {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 18px;
    }

    .btn {
      display: inline-block;
      text-decoration: none;
      background: var(--accent);
      color: white;
      padding: 12px 18px;
      border-radius: 999px;
      font-weight: bold;
      transition: transform 0.15s ease, opacity 0.15s ease;
    }

    .btn.secondary {
      background: #8f4a2d;
    }

    .btn:hover {
      opacity: 0.92;
      transform: translateY(-1px);
    }

    .footer {
      text-align: center;
      padding: 6px 20px 48px;
      font-style: italic;
    }

    .confetti-piece {
      position: fixed;
      top: -20px;
      width: 10px;
      height: 16px;
      opacity: 0.9;
      pointer-events: none;
      z-index: 9999;
      animation: fall linear forwards;
    }

    @keyframes fall {
      to {
        transform: translateY(110vh) rotate(720deg);
        opacity: 1;
      }
    }

    @media (max-width: 640px) {
      .card {
        padding: 22px;
      }

      .countdown {
        grid-template-columns: repeat(2, minmax(120px, 1fr));
      }

      .form-frame {
        min-height: 980px;
      }
    }
  </style>
</head>
<body>
  <section class="hero">
    <h1>🎉 Anniversaire surprise de Papa Cha 🎉</h1>
    <p>
      Nous organisons une belle surprise pour célébrer l’anniversaire de
      <strong>Charles Njontie, aussi appelé Papa Cha</strong>.
      Votre présence rendra cette journée encore plus spéciale.
    </p>
  </section>

  <main class="container">
    <section class="card">
      <h2>Invitation</h2>
      <p>
        Chers amis, chers proches,<br /><br />
        Nous préparons une belle surprise pour célébrer l’anniversaire de notre cher
        <strong>Papa Cha</strong>. Ce sera un moment de joie, de partage et de bonheur.
        Merci de confirmer votre présence afin de nous aider à bien organiser cette belle fête.
      </p>

      <div class="info-grid">
        <div class="info-item">
          <strong>Date</strong>
          06 Juin 2026
        </div>
        <div class="info-item">
          <strong>Heure</strong>
          14 h
        </div>
        <div class="info-item">
          <strong>Lieu</strong>
          Wilhelm Leuschner Strasse 18, Groß-Umstadt
        </div>
        <div class="info-item">
          <strong>Réponse souhaitée avant le</strong>
          06 Mai 2026
        </div>
      </div>
    </section>

    <section class="card">
      <h2>Compte à rebours</h2>
      <div class="countdown" aria-live="polite">
        <div class="countdown-box">
          <div id="days" class="countdown-number">0</div>
          <div class="countdown-label">Jours</div>
        </div>
        <div class="countdown-box">
          <div id="hours" class="countdown-number">0</div>
          <div class="countdown-label">Heures</div>
        </div>
        <div class="countdown-box">
          <div id="minutes" class="countdown-number">0</div>
          <div class="countdown-label">Minutes</div>
        </div>
        <div class="countdown-box">
          <div id="seconds" class="countdown-number">0</div>
          <div class="countdown-label">Secondes</div>
        </div>
      </div>
      <div id="countdown-message" class="countdown-message"></div>
    </section>

    <section class="card">
      <h2>Lieu de la fête</h2>
      <p>Retrouvez facilement l’adresse grâce à la carte ci-dessous.</p>
      <iframe
        class="map-frame"
        loading="lazy"
        allowfullscreen
        referrerpolicy="no-referrer-when-downgrade"
        src="https://www.google.com/maps?q=Wilhelm%20Leuschner%20Strasse%2018%2C%20Gro%C3%9F-Umstadt&output=embed">
      </iframe>
      <div class="cta-row">
        <a class="btn" target="_blank" rel="noopener noreferrer" href="https://www.google.com/maps/search/?api=1&query=Wilhelm%20Leuschner%20Strasse%2018%2C%20Gro%C3%9F-Umstadt">Ouvrir dans Google Maps</a>
      </div>
    </section>

    <section class="card">
      <h2>Confirmer votre présence</h2>
      <iframe
        class="form-frame"
        src="https://docs.google.com/forms/d/e/1FAIpQLSfhD4GC9y5bp3QaoLXC0PlHCPvk69macjIZI1ZjDlUYwX_sIw/viewform?embedded=true">
        Chargement…
      </iframe>
    </section>
  </main>

  <p class="footer">
    Nous espérons vous compter parmi nous pour faire de cette surprise un moment inoubliable ❤️
  </p>

  <script>
    const eventDate = new Date('2026-06-06T14:00:00');
    const daysEl = document.getElementById('days');
    const hoursEl = document.getElementById('hours');
    const minutesEl = document.getElementById('minutes');
    const secondsEl = document.getElementById('seconds');
    const messageEl = document.getElementById('countdown-message');

    function updateCountdown() {
      const now = new Date();
      const diff = eventDate - now;

      if (diff <= 0) {
        daysEl.textContent = '0';
        hoursEl.textContent = '0';
        minutesEl.textContent = '0';
        secondsEl.textContent = '0';
        messageEl.textContent = 'Le grand jour est arrivé 🎂';
        return;
      }

      const totalSeconds = Math.floor(diff / 1000);
      const days = Math.floor(totalSeconds / 86400);
      const hours = Math.floor((totalSeconds % 86400) / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;

      daysEl.textContent = days;
      hoursEl.textContent = hours;
      minutesEl.textContent = minutes;
      secondsEl.textContent = seconds;
      messageEl.textContent = 'La surprise approche ✨';
    }

    updateCountdown();
    setInterval(updateCountdown, 1000);

    function launchConfetti() {
      const colors = ['#b85c38', '#f4b183', '#ffd966', '#93c47d', '#8e7cc3', '#ea9999'];
      const pieces = 120;

      for (let i = 0; i < pieces; i++) {
        const confetti = document.createElement('span');
        confetti.className = 'confetti-piece';
        confetti.style.left = Math.random() * 100 + 'vw';
        confetti.style.background = colors[Math.floor(Math.random() * colors.length)];
        confetti.style.animationDuration = (3 + Math.random() * 3) + 's';
        confetti.style.transform = 'rotate(' + (Math.random() * 360) + 'deg)';
        document.body.appendChild(confetti);

        setTimeout(() => confetti.remove(), 6500);
      }
    }

    window.addEventListener('load', () => {
      launchConfetti();
      setTimeout(launchConfetti, 1200);
    });
  </script>
</body>
</html>
