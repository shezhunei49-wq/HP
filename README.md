<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>椿乃式部 ファンクラブ「花信」</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Shippori+Mincho:wght@400;500;600;800&family=Noto+Serif+JP:wght@300;400;600&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #2b2420;
    --washi: #f6efe2;
    --washi-deep: #ece2cf;
    --camellia: #8b2635;
    --camellia-soft: #c85a63;
    --gold: #b8934a;
    --gold-line: rgba(184,147,74,0.35);
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--washi);
    color: var(--ink);
    font-family: 'Noto Serif JP', serif;
    line-height: 1.9;
    overflow-x: hidden;
  }

  h1, h2, h3, .brand, .eyebrow {
    font-family: 'Shippori Mincho', serif;
  }

  a { color: inherit; text-decoration: none; }

  /* ---------- 花びら演出 ---------- */
  #petals {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 5;
  }
  .petal {
    position: absolute;
    top: -5%;
    width: 14px;
    height: 14px;
    background: radial-gradient(circle at 30% 30%, var(--camellia-soft), var(--camellia));
    border-radius: 0 60% 0 60%;
    opacity: 0.75;
    animation: fall linear infinite;
  }
  @keyframes fall {
    0%   { transform: translateY(0) translateX(0) rotate(0deg); }
    100% { transform: translateY(110vh) translateX(40px) rotate(360deg); }
  }
  @media (prefers-reduced-motion: reduce) {
    .petal { animation: none; display: none; }
  }

  /* ---------- ヘッダー ---------- */
  header {
    position: sticky;
    top: 0;
    z-index: 10;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 18px 6vw;
    background: rgba(246,239,226,0.9);
    backdrop-filter: blur(6px);
    border-bottom: 1px solid var(--gold-line);
  }
  .brand {
    font-size: 1.15rem;
    font-weight: 800;
    letter-spacing: 0.12em;
    color: var(--camellia);
  }
  .brand small {
    display: block;
    font-family: 'Noto Serif JP', serif;
    font-weight: 300;
    font-size: 0.6rem;
    letter-spacing: 0.3em;
    color: var(--ink);
    opacity: 0.6;
  }
  nav ul {
    display: flex;
    gap: 2.2rem;
    list-style: none;
    font-size: 0.85rem;
    letter-spacing: 0.08em;
  }
  nav a { position: relative; padding-bottom: 4px; }
  nav a::after {
    content: "";
    position: absolute;
    left: 0; bottom: 0;
    width: 0%;
    height: 1px;
    background: var(--camellia);
    transition: width 0.3s ease;
  }
  nav a:hover::after { width: 100%; }

  /* ---------- ヒーロー ---------- */
  .hero {
    position: relative;
    min-height: 92vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 8vh 6vw;
    background:
      radial-gradient(ellipse at 50% 0%, rgba(139,38,53,0.06), transparent 60%),
      var(--washi);
  }
  .hero::before {
    content: "";
    position: absolute;
    inset: 4vh 4vw;
    border: 1px solid var(--gold-line);
    pointer-events: none;
  }
  .eyebrow {
    font-size: 0.8rem;
    letter-spacing: 0.5em;
    color: var(--gold);
    margin-bottom: 1.6rem;
  }
  .hero h1 {
    font-size: clamp(2.6rem, 7vw, 5rem);
    font-weight: 800;
    letter-spacing: 0.08em;
    color: var(--ink);
    line-height: 1.3;
  }
  .hero h1 span {
    color: var(--camellia);
  }
  .hero p.lede {
    max-width: 34em;
    margin: 2rem auto 0;
    font-size: 1.02rem;
    color: #4a4038;
  }
  .hero .cta-row {
    margin-top: 2.6rem;
    display: flex;
    gap: 1.2rem;
    flex-wrap: wrap;
    justify-content: center;
  }
  .btn {
    display: inline-block;
    padding: 0.9rem 2.2rem;
    font-size: 0.9rem;
    letter-spacing: 0.15em;
    border: 1px solid var(--camellia);
    transition: all 0.3s ease;
  }
  .btn.primary {
    background: var(--camellia);
    color: var(--washi);
  }
  .btn.primary:hover { background: #6e1b28; }
  .btn.ghost { color: var(--camellia); }
  .btn.ghost:hover { background: rgba(139,38,53,0.08); }

  /* ---------- 共通セクション ---------- */
  section {
    padding: 7rem 6vw;
    max-width: 1080px;
    margin: 0 auto;
  }
  .section-head {
    text-align: center;
    margin-bottom: 4rem;
  }
  .section-head .eyebrow { margin-bottom: 0.8rem; }
  .section-head h2 {
    font-size: clamp(1.6rem, 3.4vw, 2.3rem);
    letter-spacing: 0.1em;
  }
  .divider {
    width: 40px;
    height: 1px;
    background: var(--gold);
    margin: 1.4rem auto 0;
  }

  /* ---------- プロフィール ---------- */
  .profile {
    display: grid;
    grid-template-columns: 0.85fr 1.15fr;
    gap: 4rem;
    align-items: center;
  }
  .profile-portrait {
    aspect-ratio: 3/4;
    background:
      linear-gradient(160deg, var(--washi-deep), var(--washi)),
      repeating-linear-gradient(45deg, rgba(139,38,53,0.05) 0 2px, transparent 2px 14px);
    border: 1px solid var(--gold-line);
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
  }
  .profile-portrait::before {
    content: "椿";
    font-family: 'Shippori Mincho', serif;
    font-size: 6rem;
    color: var(--camellia);
    opacity: 0.85;
  }
  .profile-facts dt {
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    color: var(--gold);
    margin-top: 1.4rem;
  }
  .profile-facts dt:first-child { margin-top: 0; }
  .profile-facts dd {
    font-size: 1.02rem;
    margin-top: 0.3rem;
  }

  /* ---------- お知らせ ---------- */
  .news-list { border-top: 1px solid var(--gold-line); }
  .news-item {
    display: grid;
    grid-template-columns: 140px 90px 1fr;
    gap: 1.6rem;
    align-items: baseline;
    padding: 1.6rem 0;
    border-bottom: 1px solid var(--gold-line);
  }
  .news-item time { font-size: 0.85rem; color: var(--gold); letter-spacing: 0.05em; }
  .news-tag {
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    color: var(--camellia);
    border: 1px solid var(--camellia);
    padding: 2px 8px;
    justify-self: start;
  }
  .news-item p { font-size: 0.98rem; }

  /* ---------- 会員特典 ---------- */
  .plans {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1.8rem;
  }
  .plan {
    background: #fff9ee;
    border: 1px solid var(--gold-line);
    padding: 2.4rem 2rem;
    text-align: center;
    position: relative;
  }
  .plan.featured {
    border-color: var(--camellia);
    transform: translateY(-10px);
  }
  .plan.featured::before {
    content: "推奨";
    position: absolute;
    top: -12px; left: 50%;
    transform: translateX(-50%);
    background: var(--camellia);
    color: var(--washi);
    font-size: 0.68rem;
    letter-spacing: 0.2em;
    padding: 3px 12px;
  }
  .plan h3 { font-size: 1.1rem; letter-spacing: 0.1em; }
  .plan .price {
    margin: 1rem 0 1.6rem;
    font-size: 1.9rem;
    color: var(--camellia);
    font-family: 'Shippori Mincho', serif;
  }
  .plan .price span { font-size: 0.8rem; color: var(--ink); }
  .plan ul {
    list-style: none;
    font-size: 0.88rem;
    text-align: left;
    display: flex;
    flex-direction: column;
    gap: 0.6rem;
  }
  .plan ul li::before { content: "・"; color: var(--gold); margin-right: 4px; }
  .plan .btn { margin-top: 1.8rem; width: 100%; }

  /* ---------- ギャラリー ---------- */
  .gallery-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0.6rem;
  }
  .gallery-grid div {
    aspect-ratio: 1;
    background: linear-gradient(150deg, var(--washi-deep), #f0e6d4);
    border: 1px solid var(--gold-line);
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--gold);
    font-size: 0.75rem;
    letter-spacing: 0.1em;
  }

  footer {
    text-align: center;
    padding: 3.5rem 6vw 4rem;
    border-top: 1px solid var(--gold-line);
    font-size: 0.8rem;
    color: #6b6055;
  }
  footer .brand { display: block; margin-bottom: 0.8rem; font-size: 1rem; }

  @media (max-width: 780px) {
    nav { display: none; }
    .profile { grid-template-columns: 1fr; }
    .plans { grid-template-columns: 1fr; }
    .plan.featured { transform: none; }
    .gallery-grid { grid-template-columns: repeat(2, 1fr); }
    .news-item { grid-template-columns: 1fr; gap: 0.4rem; }
  }
</style>
</head>
<body>

<div id="petals"></div>

<header>
  <div class="brand">椿乃式部<small>TSUBAKINO SHIKIBU OFFICIAL</small></div>
  <nav>
    <ul>
      <li><a href="#profile">プロフィール</a></li>
      <li><a href="#news">お知らせ</a></li>
      <li><a href="#gallery">ギャラリー</a></li>
      <li><a href="#plans">入会案内</a></li>
    </ul>
  </nav>
</header>

<section class="hero">
  <p class="eyebrow">FAN CLUB — 花信</p>
  <h1>言の葉に、<br><span>椿</span>を添えて。</h1>
  <p class="lede">椿乃式部 公式ファンクラブ「花信（かしん）」へようこそ。四季の便り、限定の物語、会員限定の集いを通じて、式部の世界をより深くお届けします。</p>
  <div class="cta-row">
    <a href="#plans" class="btn primary">入会案内を見る</a>
    <a href="#news" class="btn ghost">最新のお知らせ</a>
  </div>
</section>

<section id="profile">
  <div class="section-head">
    <p class="eyebrow">PROFILE</p>
    <h2>椿乃式部について</h2>
    <div class="divider"></div>
  </div>
  <div class="profile">
    <div class="profile-portrait"></div>
    <dl class="profile-facts">
      <dt>二つ名</dt>
      <dd>言の葉の式部</dd>
      <dt>好きなもの</dt>
      <dd>冬の椿、和歌、雨上がりの庭</dd>
      <dt>活動</dt>
      <dd>物語の朗読、和歌の創作、季節ごとの便り</dd>
      <dt>ファンの呼び名</dt>
      <dd>花守（はなもり）</dd>
    </dl>
  </div>
</section>

<section id="news">
  <div class="section-head">
    <p class="eyebrow">NEWS</p>
    <h2>お知らせ</h2>
    <div class="divider"></div>
  </div>
  <div class="news-list">
    <div class="news-item">
      <time>2026.08.01</time>
      <span class="news-tag">配信</span>
      <p>秋の夜長に贈る朗読配信「文月抄」の開催が決定しました。</p>
    </div>
    <div class="news-item">
      <time>2026.07.20</time>
      <span class="news-tag">会員特典</span>
      <p>会員限定の書き下ろし和歌集、第三集を公開しました。</p>
    </div>
    <div class="news-item">
      <time>2026.07.05</time>
      <span class="news-tag">グッズ</span>
      <p>椿柄の扇子と文箱のセットを数量限定で受注いたします。</p>
    </div>
  </div>
</section>

<section id="gallery">
  <div class="section-head">
    <p class="eyebrow">GALLERY</p>
    <h2>ギャラリー</h2>
    <div class="divider"></div>
  </div>
  <div class="gallery-grid">
    <div>春の間</div><div>夏の間</div><div>秋の間</div><div>冬の間</div>
    <div>朗読会</div><div>和歌帖</div><div>私室</div><div>庭園</div>
  </div>
</section>

<section id="plans">
  <div class="section-head">
    <p class="eyebrow">MEMBERSHIP</p>
    <h2>入会案内</h2>
    <div class="divider"></div>
  </div>
  <div class="plans">
    <div class="plan">
      <h3>初花</h3>
      <div class="price">¥500<span>/月</span></div>
      <ul>
        <li>会員限定お知らせの閲覧</li>
        <li>月次だより</li>
      </ul>
      <a href="#" class="btn ghost">選ぶ</a>
    </div>
    <div class="plan featured">
      <h3>満開</h3>
      <div class="price">¥1,200<span>/月</span></div>
      <ul>
        <li>初花の特典すべて</li>
        <li>限定朗読音源の配信</li>
        <li>会員証・壁紙の配布</li>
      </ul>
      <a href="#" class="btn primary">選ぶ</a>
    </div>
    <div class="plan">
      <h3>永久花</h3>
      <div class="price">¥2,800<span>/月</span></div>
      <ul>
        <li>満開の特典すべて</li>
        <li>年に一度の書状</li>
        <li>限定グッズ優先案内</li>
      </ul>
      <a href="#" class="btn ghost">選ぶ</a>
    </div>
  </div>
</section>

<footer>
  <span class="brand">椿乃式部 Official Fan Club「花信」</span>
  © 2026 Tsubakino Shikibu Fan Club. All rights reserved.
</footer>

<script>
  // 花びらを生成
  const container = document.getElementById('petals');
  const petalCount = 18;
  for (let i = 0; i < petalCount; i++) {
    const p = document.createElement('div');
    p.className = 'petal';
    const left = Math.random() * 100;
    const duration = 8 + Math.random() * 10;
    const delay = Math.random() * 12;
    const size = 8 + Math.random() * 10;
    p.style.left = left + 'vw';
    p.style.width = size + 'px';
    p.style.height = size + 'px';
    p.style.animationDuration = duration + 's';
    p.style.animationDelay = delay + 's';
    container.appendChild(p);
  }

  // スムーススクロール
  document.querySelectorAll('nav a').forEach(link => {
    link.addEventListener('click', e => {
      e.preventDefault();
      const target = document.querySelector(link.getAttribute('href'));
      if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
    });
  });
</script>

</body>
</html>
