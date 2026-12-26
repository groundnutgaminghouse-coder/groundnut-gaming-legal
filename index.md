
<style>
  :root {
    --studio-bg: #101b2d;
    --studio-blue: #315f91;
    --studio-text: #26364a;
    --studio-muted: #64748b;
  }

  .studio-page {
    max-width: 960px;
    margin: 0 auto;
    color: var(--studio-text);
    font-family: Arial, sans-serif;
  }

  .studio-hero {
    background: linear-gradient(135deg, #101b2d, #24466a);
    color: white;
    padding: 54px 36px;
    border-radius: 18px;
    margin: 20px 0 32px;
  }

  .studio-brand {
    font-size: 14px;
    font-weight: bold;
    letter-spacing: 2px;
  }

  .studio-hero h1 {
    color: white;
    font-size: clamp(32px, 6vw, 52px);
    margin: 48px 0 12px;
    line-height: 1.15;
  }

  .studio-hero p {
    color: #d2deeb;
    font-size: 17px;
    line-height: 1.7;
  }

  .studio-label {
    color: #a9c8ee;
    font-size: 12px;
    font-weight: bold;
    letter-spacing: 2px;
  }

  .studio-game {
    background: #f3f6fa;
    border: 1px solid #e1e8f0;
    border-radius: 16px;
    padding: 28px;
    margin: 20px 0;
  }

  .studio-status {
    display: inline-block;
    background: #d9f3e5;
    color: #17653d;
    border-radius: 20px;
    padding: 6px 12px;
    font-size: 12px;
    font-weight: bold;
  }

  .studio-game h3 {
    margin-bottom: 8px;
    font-size: 25px;
  }

  .studio-game p,
  .studio-about p {
    color: var(--studio-muted);
    line-height: 1.8;
  }

  .studio-section {
    padding: 20px 4px;
    margin: 24px 0;
  }

  .studio-section h2 {
    font-size: 23px;
    margin-bottom: 12px;
  }

  .studio-links {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 12px;
    margin-top: 18px;
  }

  .studio-links a {
    display: block;
    text-decoration: none;
    color: #24558a;
    background: #f3f6fa;
    border: 1px solid #e1e8f0;
    padding: 17px;
    border-radius: 10px;
    font-weight: bold;
  }

  .studio-links a:hover {
    background: #e8f0fa;
  }

  .studio-footer {
    border-top: 1px solid #e2e8f0;
    padding: 26px 0;
    margin-top: 35px;
    text-align: center;
    color: var(--studio-muted);
    font-size: 13px;
    line-height: 1.8;
  }

  @media (max-width: 600px) {
    .studio-hero {
      padding: 35px 22px;
    }

    .studio-game {
      padding: 22px;
    }
  }
</style>

<div class="studio-page">

  <header class="studio-hero">
    <div class="studio-brand">GROUNDNUT GAMING HOUSE</div>

    <h1>Games made to be enjoyed.</h1>

    <p>
      Welcome to Groundnut Gaming House, an independent
      game development studio creating mobile gaming
      experiences.
    </p>
  </header>

  <section class="studio-section">
    <div class="studio-label">OUR GAMES</div>
    <h2>Discover Our Games</h2>

    <div class="studio-game">
      <span class="studio-status">EARLY ACCESS</span>

      <h3>Titan Art Puzzle</h3>

      <p>
        Enjoy a relaxing picture puzzle experience.
        Explore beautiful images, solve puzzles, and
        challenge yourself across Normal, Hard, and
        Super Hard difficulty levels.
      </p>

      <p><strong>Platform:</strong> Android</p>
      <p><strong>Release stage:</strong> Early Access</p>
    </div>
  </section>

  <section class="studio-section studio-about">
    <h2>About Groundnut Gaming House</h2>

    <p>
      Groundnut Gaming House is an independent game
      development studio based in India. We create
      mobile games with a focus on enjoyable gameplay
      experiences.
    </p>
  </section>

  <section class="studio-section">
    <h2>Legal & Support</h2>

    <p>
      Find important information about our games,
      privacy practices, and terms of use.
    </p>

    <div class="studio-links">
      <a href="/titan-art-puzzle/privacy-policy/">
        Privacy Policy →
      </a>

      <a href="/titan-art-puzzle/terms-and-conditions/">
        Terms & Conditions →
      </a>

      <a href="mailto:groundnutgaminghouse@gmail.com">
        Contact Us →
      </a>

      <a href="/app-ads.txt">
        Authorized Ad Partners →
      </a>
    </div>
  </section>

  <footer class="studio-footer">
    <strong>Groundnut Gaming House</strong><br>
    India<br>
    groundnutgaminghouse@gmail.com
    <br><br>
    © 2026 Groundnut Gaming House.
    All rights reserved.
  </footer>

</div>
