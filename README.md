<!DOCTYPE html>
<html lang="ar" dir="rtl" data-lang="ar">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>العقبة: لون البحر – شط الغندور | Aqaba: The Color of the Sea</title>
<meta name="description" content="دليلك لتصوير البحر بشط الغندور بالعقبة: نقاط التصوير، نشاطات البحر، واحسن اوقات الضو.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&family=Inter:wght@300;400;500;600;700;900&display=swap" rel="stylesheet">
<style>
:root {
  --white: #FFFFFF;
  --off-white: #F7F9FB;
  --black: #0D1117;
  --black-soft: #1C2530;
  --blue: #0A4D68;
  --blue-light: #2E86C1;
  --blue-pale: #E6F1F7;
  --blue-deep: #06283D;
  --text-muted: #5A6B7B;
  --radius: 10px;
  --container: 1200px;
  --shadow: 0 6px 24px rgba(10, 77, 104, 0.10);
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  background: var(--white);
  color: var(--black);
  line-height: 1.7;
  min-height: 100vh;
}

html[data-lang="ar"] body { font-family: 'Tajawal', 'Inter', sans-serif; }
html[data-lang="en"] body { font-family: 'Inter', 'Tajawal', sans-serif; }

img { display: block; width: 100%; height: 100%; object-fit: cover; }

.header {
  position: sticky;
  top: 0;
  background: var(--black);
  z-index: 100;
  box-shadow: 0 2px 12px rgba(0,0,0,0.25);
}

.nav {
  max-width: var(--container);
  margin: 0 auto;
  padding: 0.9rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1.5rem;
}

.logo {
  font-weight: 900;
  font-size: 1.15rem;
  color: var(--white);
  text-decoration: none;
  white-space: nowrap;
  display: flex;
  align-items: center;
  gap: 0.5rem;
  cursor: pointer;
}

.logo span.dot {
  width: 10px; height: 10px;
  background: var(--blue-light);
  border-radius: 50%;
  display: inline-block;
}

.nav-links {
  display: flex;
  gap: 0.3rem;
  list-style: none;
  flex-wrap: wrap;
  align-items: center;
}

.nav-links a {
  color: #C8D2DC;
  text-decoration: none;
  padding: 0.5rem 0.9rem;
  border-radius: var(--radius);
  font-size: 0.93rem;
  transition: all 0.2s;
  cursor: pointer;
  font-weight: 500;
}

.nav-links a:hover,
.nav-links a:focus-visible {
  color: var(--white);
  background: rgba(46,134,193,0.35);
  outline: none;
}

.nav-links a.active,
.nav-links a.active:hover {
  background: var(--blue-light);
  color: var(--white);
  box-shadow: 0 0 0 1px rgba(255,255,255,0.15) inset;
}

.footer-links a:hover { color: var(--blue-light); }

.lang-btn {
  background: transparent;
  border: 1.5px solid #3A4754;
  color: var(--white);
  padding: 0.4rem 0.9rem;
  border-radius: 999px;
  cursor: pointer;
  font-size: 0.82rem;
  font-family: inherit;
  font-weight: 700;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  transition: all 0.2s;
  white-space: nowrap;
}
.lang-btn:hover { background: var(--blue-light); border-color: var(--blue-light); }
.lang-btn svg { width: 14px; height: 14px; }

main {
  max-width: var(--container);
  margin: 0 auto;
  padding: 0 2rem 3rem;
  min-height: calc(100vh - 200px);
}

.page { display: none; animation: fadeIn 0.4s ease; }
.page.active { display: block; }

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

h1 {
  font-size: clamp(2rem, 5vw, 3.4rem);
  font-weight: 900;
  line-height: 1.2;
  color: var(--black);
}

h2 {
  font-size: clamp(1.5rem, 3vw, 2.2rem);
  font-weight: 800;
  margin-bottom: 1rem;
  color: var(--black);
}

h3 {
  font-size: 1.25rem;
  font-weight: 700;
  margin-bottom: 0.5rem;
  color: var(--blue-deep);
}

p { color: var(--text-muted); margin-bottom: 1rem; font-size: 1rem; }

.lead { font-size: 1.15rem; color: var(--text-muted); max-width: 720px; }

.hero {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  min-height: 460px;
  margin: 2rem 0;
  background: var(--blue-deep);
  display: flex;
  align-items: flex-end;
  box-shadow: var(--shadow);
}

.hero img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  z-index: 1;
}

.hero::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(6,40,61,0.92) 0%, rgba(6,40,61,0.55) 45%, rgba(6,40,61,0.15) 100%);
  z-index: 2;
}

.hero-content {
  position: relative;
  z-index: 3;
  padding: 2.5rem;
  color: var(--white);
  max-width: 720px;
}

.hero-content h1 { color: var(--white); margin-bottom: 0.6rem; }
.hero-content p {
  color: #DCE6EE;
  font-size: 1.1rem;
  margin-bottom: 1.5rem;
  max-width: 600px;
}

.hero-badge {
  display: inline-block;
  background: var(--blue-light);
  color: var(--white);
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  font-size: 0.8rem;
  font-weight: 700;
  margin-bottom: 1rem;
  letter-spacing: 0.5px;
}

.btn {
  display: inline-block;
  background: var(--blue);
  color: var(--white);
  padding: 0.85rem 2rem;
  border-radius: var(--radius);
  text-decoration: none;
  font-weight: 700;
  border: none;
  cursor: pointer;
  font-size: 1rem;
  font-family: inherit;
  transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
}

.btn:hover {
  background: var(--blue-deep);
  transform: translateY(-2px);
  box-shadow: 0 8px 22px rgba(10,77,104,0.35);
}

.btn.light {
  background: var(--white);
  color: var(--blue-deep);
}
.btn.light:hover { background: var(--blue-pale); box-shadow: 0 8px 22px rgba(255,255,255,0.25); }

.btn:disabled { opacity: 0.6; cursor: not-allowed; transform: none; }

.cta-section { text-align: center; margin: 3rem 0 1rem; }

.grid-3 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
  margin-top: 2rem;
}

.card {
  background: var(--white);
  border-radius: 16px;
  overflow: hidden;
  border: 1px solid #E3EAF0;
  transition: transform 0.25s, box-shadow 0.25s;
  display: flex;
  flex-direction: column;
  cursor: pointer;
}

.card:hover { transform: translateY(-5px); box-shadow: var(--shadow); }

.card-img { height: 200px; position: relative; overflow: hidden; }
.card-img img { transition: transform 0.5s; }
.card:hover .card-img img { transform: scale(1.06); }

.card-badge {
  position: absolute;
  top: 0.8rem;
  right: 0.8rem;
  background: var(--blue);
  color: var(--white);
  padding: 0.25rem 0.7rem;
  border-radius: 999px;
  font-size: 0.72rem;
  font-weight: 700;
  z-index: 2;
}
html[data-lang="en"] .card-badge { right: auto; left: 0.8rem; }

.card-body { padding: 1.3rem; flex: 1; display: flex; flex-direction: column; }
.card-body h3 { color: var(--blue); font-size: 1.15rem; margin-bottom: 0.4rem; }
.card-body p { font-size: 0.92rem; margin-bottom: 0.9rem; flex: 1; }

.spot-row {
  display: flex;
  align-items: center;
  gap: 1.2rem;
  padding: 1rem;
  background: var(--off-white);
  border-radius: 14px;
  margin-bottom: 0.9rem;
  border: 1px solid #EAF0F5;
  transition: background 0.2s, border-color 0.2s;
}

.spot-row:hover { background: var(--blue-pale); border-color: var(--blue-light); }

.spot-thumb {
  width: 110px;
  height: 80px;
  border-radius: 10px;
  overflow: hidden;
  flex-shrink: 0;
}

.spot-info { flex: 1; }
.spot-info h4 { font-size: 1.05rem; color: var(--black); margin-bottom: 0.15rem; font-weight: 700; }
.spot-info .meta {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  margin-top: 0.35rem;
}
.spot-info .meta span {
  font-size: 0.8rem;
  color: var(--blue);
  background: var(--white);
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  border: 1px solid #D3E3EC;
  font-weight: 600;
}
.spot-info .why {
  margin: 0.55rem 0 0;
  padding-top: 0.55rem;
  border-top: 1px dashed #D3E3EC;
  color: var(--text-muted);
  font-size: 0.88rem;
}
.spot-info .why strong { color: var(--blue-deep); }

.contact-wrap {
  max-width: 700px;
  margin: 0 auto;
}

.form {
  background: var(--off-white);
  padding: 2rem;
  border-radius: 16px;
  border: 1px solid #EAF0F5;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group { display: flex; flex-direction: column; gap: 0.4rem; }

.form-group label {
  font-size: 0.92rem;
  color: var(--black);
  font-weight: 700;
}

.form-group input,
.form-group textarea,
.form-group select {
  background: var(--white);
  border: 1.5px solid #D3E3EC;
  color: var(--black);
  padding: 0.8rem 1rem;
  border-radius: 10px;
  font-family: inherit;
  font-size: 1rem;
  transition: border-color 0.2s, box-shadow 0.2s;
  width: 100%;
}

.form-group input:focus,
.form-group textarea:focus,
.form-group select:focus {
  outline: none;
  border-color: var(--blue-light);
  box-shadow: 0 0 0 3px rgba(46,134,193,0.15);
}

.form-group textarea { resize: vertical; min-height: 130px; }

.contact-info {
  margin-top: 2rem;
  padding: 1.5rem;
  background: var(--blue-pale);
  border-radius: 14px;
  text-align: center;
}
.contact-info h3 { color: var(--blue); margin-bottom: 0.5rem; }
.contact-info p { margin: 0.3rem 0; font-size: 0.95rem; }
.contact-info a { color: var(--blue); font-weight: 700; }

.footer {
  background: var(--black);
  color: #C8D2DC;
  padding: 2.5rem 2rem 1.5rem;
  margin-top: 4rem;
}

.footer-inner {
  max-width: var(--container);
  margin: 0 auto;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 2rem;
}

.footer-brand h4 { color: var(--white); font-size: 1.1rem; margin-bottom: 0.4rem; }
.footer-brand p { color: #8FA0B0; font-size: 0.85rem; margin: 0; }

.footer-links {
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
}
.footer-links a {
  color: #C8D2DC;
  text-decoration: none;
  font-size: 0.9rem;
  cursor: pointer;
}
.footer-links a:hover { color: var(--white); }

.footer-bottom {
  max-width: var(--container);
  margin: 1.5rem auto 0;
  padding-top: 1.2rem;
  border-top: 1px solid #2A3540;
  text-align: center;
  font-size: 0.8rem;
  color: #6B7C8C;
}

@media (max-width: 860px) {
  .form-row { grid-template-columns: 1fr; }
}

@media (max-width: 768px) {
  .nav { flex-direction: column; gap: 0.8rem; padding: 0.9rem 1rem; }
  .nav-links { justify-content: center; gap: 0.25rem; }
  .nav-links a { padding: 0.45rem 0.7rem; font-size: 0.82rem; }
  main { padding: 0 1rem 2rem; }
  .hero { min-height: 360px; }
  .hero-content { padding: 1.5rem; }
  .spot-row { flex-direction: column; text-align: center; }
  .spot-thumb { width: 100%; height: 140px; }
  .spot-info .meta { justify-content: center; }
  .form { padding: 1.3rem; }
}
</style>
</head>
<body>

<header class="header">
  <nav class="nav">
    <a class="logo" onclick="go('home')"><span class="dot"></span> <span data-ar="العقبة: لون البحر" data-en="Aqaba: The Color of the Sea">العقبة: لون البحر</span></a>
    <ul class="nav-links">
      <li><a onclick="go('home')" data-nav="home" class="active" data-ar="الرئيسية" data-en="Home">الرئيسية</a></li>
      <li><a onclick="go('places')" data-nav="places" data-ar="نقاط التصوير" data-en="Photo Spots">نقاط التصوير</a></li>
      <li><a onclick="go('activities')" data-nav="activities" data-ar="نشاطات بالبحر" data-en="Sea Activities">نشاطات بالبحر</a></li>
      <li><a onclick="go('times')" data-nav="times" data-ar="احسن وقت للتصوير" data-en="Best Photo Times">احسن وقت للتصوير</a></li>
      <li><a onclick="go('contact')" data-nav="contact" data-ar="احكي معنا" data-en="Contact">احكي معنا</a></li>
      <li><button class="lang-btn" onclick="toggleLang()" id="langBtn" aria-label="Switch language">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" aria-hidden="true"><circle cx="12" cy="12" r="10"/><path d="M2 12h20M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
        <span id="langText">English</span>
      </button></li>
    </ul>
  </nav>
</header>

<main>

  <!-- الصفحة 1: الرئيسية -->
  <section id="page-home" class="page active">

    <div class="hero">
      <img src="https://lh3.googleusercontent.com/d/1v6bzNnhwKV2xUjWIhUl3NRs5Z85VhJzK" alt="مي البحر الاحمر الفيروزية جنب الشط">
      <div class="hero-content">
        <span class="hero-badge" data-ar="حملة سوني لاستكشاف العقبة – شط الغندور" data-en="Sony Exploration Campaign – Al-Ghandour Beach">حملة سوني لاستكشاف العقبة – شط الغندور</span>
        <h1 data-ar="العقبة: لون البحر" data-en="Aqaba: The Color of the Sea">العقبة: لون البحر</h1>
        <p data-ar="من شط الغندور بنص العقبة: الوان البحر الاحمر، حركة الموج، القوارب، والشمس وهي بتغيب ورا جبال الخليج." data-en="From Al-Ghandour Beach in the heart of Aqaba: the colors of the Red Sea, moving waves, boats, and the sunset behind the gulf's mountains.">من شط الغندور بنص العقبة: الوان البحر الاحمر، حركة الموج، القوارب، والشمس وهي بتغيب ورا جبال الخليج.</p>
        <a class="btn light" onclick="go('places')" data-ar="شوف وين تصور" data-en="Discover Photo Spots">شوف وين تصور</a>
      </div>
    </div>

    <div style="text-align:center; margin:3rem 0 1rem;">
      <h2 data-ar="دليلك لتصوير البحر" data-en="Sea Photography Guide">دليلك لتصوير البحر</h2>
      <p class="lead" style="margin:0 auto;" data-ar="كل شي بهالدليل عن البحر وبس: وين تصور على شط الغندور، شو تجرب بالمي، وايمتى الضوء بكون احلى." data-en="This guide is all about the sea: where to shoot on Al-Ghandour Beach, what to try on the water, and when the light is at its best.">كل شي بهالدليل عن البحر وبس: وين تصور على شط الغندور، شو تجرب بالمي، وايمتى الضوء بكون احلى.</p>
    </div>

    <div class="grid-3">
      <div class="card" onclick="go('places')">
        <div class="card-img">
          <img src="https://lh3.googleusercontent.com/d/1MrO7sHEh9sj4oNCar6HmopHjlfSVlBMg" alt="نقاط التصوير">
          <span class="card-badge" data-ar="نقاط التصوير" data-en="Photo Spots">نقاط التصوير</span>
        </div>
        <div class="card-body">
          <h3 data-ar="وين تصور البحر" data-en="Sea Photo Spots">وين تصور البحر</h3>
          <p data-ar="خمس زوايا على شط الغندور وحوله، كل وحدة بتعطيك لون ومزاج مختلف للبحر." data-en="Five angles on and around Al-Ghandour Beach, each giving the sea a different color and mood.">خمس زوايا على شط الغندور وحوله، كل وحدة بتعطيك لون ومزاج مختلف للبحر.</p>
        </div>
      </div>

      <div class="card" onclick="go('activities')">
        <div class="card-img">
          <img src="https://lh3.googleusercontent.com/d/1Gd1-r3HCVjaHtDv6ZMyZNiuzSb0CS-y0" alt="غطس بين السمك تحت المي">
          <span class="card-badge" data-ar="نشاطات بالبحر" data-en="Sea Activities">نشاطات بالبحر</span>
        </div>
        <div class="card-body">
          <h3 data-ar="نشاطات بالبحر جربها" data-en="Sea Activities to Experience">نشاطات بالبحر جربها</h3>
          <p data-ar="من القارب الزجاجي للغطس السطحي، عيش البحر من جوا وصوره." data-en="From glass-bottom boats to snorkeling, experience the sea from within and photograph it.">من القارب الزجاجي للغطس السطحي، عيش البحر من جوا وصوره.</p>
        </div>
      </div>

      <div class="card" onclick="go('times')">
        <div class="card-img">
        <img src="https://lh3.googleusercontent.com/d/1qNMs1fBxKCyu6xv5UJB047hi3MUKiqYF" alt="سطح البحر مع ضوء الشمس">
          <span class="card-badge" data-ar="وقت التصوير" data-en="Photo Times">وقت التصوير</span>
        </div>
        <div class="card-body">
          <h3 data-ar="احسن وقت تصور فيه البحر" data-en="Best Times to Shoot the Sea">احسن وقت تصور فيه البحر</h3>
          <p data-ar="لون البحر بتغير مع الضوء. هاي احسن الاوقات لتصوير المي بالغندور." data-en="The sea's color changes with the light. These are the best times to shoot the water at Al-Ghandour.">لون البحر بتغير مع الضوء. هاي احسن الاوقات لتصوير المي بالغندور.</p>
        </div>
      </div>
    </div>

    <div class="cta-section">
      <a class="btn" onclick="go('contact')" data-ar="احكي معنا" data-en="Contact Us">احكي معنا</a>
    </div>
  </section>

  <!-- الصفحة 2: نقاط التصوير -->
  <section id="page-places" class="page">
    <div style="text-align:center; margin:2rem 0;">
      <h1 data-ar="وين تصور البحر بالغندور" data-en="Sea Photo Spots at Al-Ghandour">وين تصور البحر بالغندور</h1>
      <p class="lead" style="margin:0.8rem auto 0;" data-ar="خمس زوايا للبحر على شط الغندور وحوله. كل وحدة الها لونها وجوها." data-en="Five angles on the sea at and around Al-Ghandour Beach. Each has its own color and mood.">خمس زوايا للبحر على شط الغندور وحوله. كل وحدة الها لونها وجوها.</p>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1qNMs1fBxKCyu6xv5UJB047hi3MUKiqYF" alt="شط رملي ومي صافية"></div>
      <div class="spot-info">
        <h4 data-ar="شط الغندور الرملي" data-en="Al-Ghandour Sandy Beach">شط الغندور الرملي</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="الشط العام بنص العقبة جنب ممشى البحر. منه بتشوف البحر الاحمر مفتوح قدامك والجبال على الطرف الثاني من الخليج، ومناسب للقطات واسعة للمي والسما." data-en="The public beach in central Aqaba along the corniche. It opens onto the Red Sea with mountains across the gulf, ideal for wide shots of water and sky.">الشط العام بنص العقبة جنب ممشى البحر. منه بتشوف البحر الاحمر مفتوح قدامك والجبال على الطرف الثاني من الخليج، ومناسب للقطات واسعة للمي والسما.</p>
        <p class="why"><strong data-ar="ليش تصور هون؟" data-en="Why shoot here?">ليش تصور هون؟</strong> <span data-ar="لانه بعطيك الصورة الاساسية للحملة: درجات الازرق والفيروزي من الشط لعمق البحر باطار واحد." data-en="It gives the campaign's key image: shades of blue and turquoise from the shore to deep water in one frame.">لانه بعطيك الصورة الاساسية للحملة: درجات الازرق والفيروزي من الشط لعمق البحر باطار واحد.</span></p>
        <div class="meta">
          <span data-ar="الصبح او قبل المغرب" data-en="Morning or before sunset">الصبح او قبل المغرب</span>
          <span data-ar="لقطات واسعة للبحر" data-en="Wide sea shots">لقطات واسعة للبحر</span>
        </div>
      </div>
    </div>

 <div class="spot-row">
  <div class="spot-thumb">
    <img src="https://lh3.googleusercontent.com/d/1h62rNhqMeJxVKcLddnrR1CRBSi9MH8Lr"
         alt="موجة بتتكسر على الشط" loading="lazy">
  </div>
  <div class="spot-info">
    <h4 data-ar="خط الموج على الشط" data-en="The Waterline at the Shore">خط الموج على الشط</h4>
    <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="المكان اللي بلتقي فيه الموج بالرمل. نزل الكاميرا لمستوى قريب من المي عشان تبين حركة الموج وشفافية المي فوق الرمل." data-en="Where the waves meet the sand. Lower your camera close to the water to show wave motion and the clarity of water over sand.">المكان اللي بلتقي فيه الموج بالرمل. نزل الكاميرا لمستوى قريب من المي عشان تبين حركة الموج وشفافية المي فوق الرمل.</p>
    <p class="why"><strong data-ar="ليش تصور هون؟" data-en="Why shoot here?">ليش تصور هون؟</strong> <span data-ar="لانه بعطيك تفاصيل قريبة للبحر: الرغوة، الانعكاس، واثر الموج على الرمل. دير بالك عالكاميرا من رشة المي المالحة." data-en="It offers close details of the sea: foam, reflections, and wave patterns on sand. Protect your camera from salt spray.">لانه بعطيك تفاصيل قريبة للبحر: الرغوة، الانعكاس، واثر الموج على الرمل. دير بالك عالكاميرا من رشة المي المالحة.</span></p>
    <div class="meta">
      <span data-ar="اي وقت الضو فيه ناعم" data-en="Any soft-light time">اي وقت الضو فيه ناعم</span>
      <span data-ar="تفاصيل وحركة" data-en="Details and motion">تفاصيل وحركة</span>
    </div>
  </div>
</div>

<div class="spot-row">
  <div class="spot-thumb">
    <img src="https://lh3.googleusercontent.com/d/1v6bzNnhwKV2xUjWIhUl3NRs5Z85VhJzK"
         alt="قوارب واقفة عالبحر" loading="lazy">
  </div>
  <div class="spot-info">
    <h4 data-ar="القوارب الواقفة جنب الغندور" data-en="Boats Moored near Al-Ghandour">القوارب الواقفة جنب الغندور</h4>
    <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="قوارب الرحلات والقوارب اللي ارضها زجاج والقوارب الصغيرة بتوقف قريب من الشط. الوانها بتعمل تباين حلو مع ازرق البحر." data-en="Tour boats, glass-bottom boats, and small boats moor close to shore. Their colors contrast beautifully with the blue sea.">قوارب الرحلات والقوارب اللي ارضها زجاج والقوارب الصغيرة بتوقف قريب من الشط. الوانها بتعمل تباين حلو مع ازرق البحر.</p>
    <p class="why"><strong data-ar="ليش تصور هون؟" data-en="Why shoot here?">ليش تصور هون؟</strong> <span data-ar="لان القارب بعطي البحر حجم وحكاية. استاذن قبل ما تصور الصيادين او اصحاب القوارب عن قرب." data-en="A boat gives the sea scale and a story. Ask permission before photographing fishermen or boat owners up close.">لان القارب بعطي البحر حجم وحكاية. استاذن قبل ما تصور الصيادين او اصحاب القوارب عن قرب.</span></p>
    <div class="meta">
      <span data-ar="الصبح" data-en="Morning">الصبح</span>
      <span data-ar="قوارب والوان" data-en="Boats and color">قوارب والوان</span>
    </div>
  </div>
</div>

   <div class="spot-row">
  <div class="spot-thumb">
    <img src="https://lh3.googleusercontent.com/d/1MaCHKnBzQvLRmZC1B-9T7LB-LYbZT6PU"
         alt="منظر من فوق لموج البحر" loading="lazy">
  </div>
  <div class="spot-info">
    <h4 data-ar="ممشى البحر اللي بطل على الخليج" data-en="The Corniche Overlooking the Gulf">ممشى البحر اللي بطل على الخليج</h4>
    <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="ممشى البحر جنب الغندور بعطيك زاوية اعلى شوي على البحر. منه بتقدر تصور الخليج كله والقوارب وهي ماشية على سطح المي." data-en="The corniche promenade next to Al-Ghandour gives a slightly higher angle on the sea, useful for capturing the stretch of the gulf and boats moving across the water.">ممشى البحر جنب الغندور بعطيك زاوية اعلى شوي على البحر. منه بتقدر تصور الخليج كله والقوارب وهي ماشية على سطح المي.</p>
    <p class="why"><strong data-ar="ليش تصور هون؟" data-en="Why shoot here?">ليش تصور هون؟</strong> <span data-ar="لان الارتفاع البسيط بوضح طبقات لون البحر، من الفاتح قرب الشط للازرق الغامق بالعمق." data-en="The slight height reveals the layers of sea color, from light near the shore to deep blue offshore.">لان الارتفاع البسيط بوضح طبقات لون البحر، من الفاتح قرب الشط للازرق الغامق بالعمق.</span></p>
    <div class="meta">
      <span data-ar="الصبح او العصر" data-en="Morning or afternoon">الصبح او العصر</span>
      <span data-ar="طبقات لون البحر" data-en="Layers of sea color">طبقات لون البحر</span>
    </div>
  </div>
</div>

    <div class="spot-row">
  <div class="spot-thumb">
    <img src="https://lh3.googleusercontent.com/d/1Ekmn-e8B5PQL_esnyRxJgs7MuqNMpAKf"
         alt="البحر وقت المغرب" loading="lazy">
  </div>
  <div class="spot-info">
    <h4 data-ar="الخليج وقت المغرب" data-en="The Gulf Horizon at Sunset">الخليج وقت المغرب</h4>
    <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="من الغندور الشمس بتغيب ناحية الجبال على الطرف الغربي من الخليج، والسما والمي بتتلون بالذهبي والبرتقالي والوردي." data-en="From Al-Ghandour the sun sets toward the mountains on the western side of the gulf, painting the sky and water gold, orange, and pink.">من الغندور الشمس بتغيب ناحية الجبال على الطرف الغربي من الخليج، والسما والمي بتتلون بالذهبي والبرتقالي والوردي.</p>
    <p class="why"><strong data-ar="ليش تصور هون؟" data-en="Why shoot here?">ليش تصور هون؟</strong> <span data-ar="لانها اقوى لحظة لون بالبحر. خلي الافق مستوي وحط قارب او موجة بمقدمة الصورة." data-en="It's the sea's most colorful moment. Keep the horizon level and place a boat or wave in the foreground.">لانها اقوى لحظة لون بالبحر. خلي الافق مستوي وحط قارب او موجة بمقدمة الصورة.</span></p>
    <div class="meta">
      <span data-ar="الساعة الذهبية والمغرب" data-en="Golden hour and sunset">الساعة الذهبية والمغرب</span>
      <span data-ar="انعكاس الالوان على المي" data-en="Color reflections on water">انعكاس الالوان على المي</span>
    </div>
  </div>
</div>

    <div class="cta-section">
      <a class="btn" onclick="go('activities')" data-ar="شوف النشاطات بالبحر" data-en="See Sea Activities">شوف النشاطات بالبحر</a>
    </div>
  </section>

  <!-- الصفحة 3: نشاطات بالبحر -->
  <section id="page-activities" class="page">
    <div style="text-align:center; margin:2rem 0;">
      <h1 data-ar="نشاطات بالبحر بالعقبة" data-en="Sea Activities in Aqaba">نشاطات بالبحر بالعقبة</h1>
      <p class="lead" style="margin:0.8rem auto 0;" data-ar="خمس نشاطات كلها بالبحر وعلى الشط. مش بس تشوف، جرب وصور." data-en="Five activities, all on the sea and shore. Don't just watch: try and photograph.">خمس نشاطات كلها بالبحر وعلى الشط. مش بس تشوف، جرب وصور.</p>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1v6bzNnhwKV2xUjWIhUl3NRs5Z85VhJzK" alt="قارب على سطح البحر"></div>
      <div class="spot-info">
        <h4 data-ar="رحلة بالقارب الزجاجي" data-en="Glass-Bottom Boat Trip">رحلة بالقارب الزجاجي</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="رحلات القوارب الزجاجية بتنطلق من منطقة الشط بوسط العقبة. بتشوف الشعاب والاسماك من ارضية القارب الشفافة بدون ما تنزل عالمي." data-en="Glass-bottom boat trips leave from the central Aqaba shoreline. See reefs and fish through the transparent floor without entering the water.">رحلات القوارب الزجاجية بتنطلق من منطقة الشط بوسط العقبة. بتشوف الشعاب والاسماك من ارضية القارب الشفافة بدون ما تنزل عالمي.</p>
        <p class="why"><strong data-ar="ليش تجربه؟" data-en="Why choose it?">ليش تجربه؟</strong> <span data-ar="لانه بعطيك صور للبحر من جوا ومن برا بنفس الرحلة. لصق العدسة بالزجاج بخفف الانعكاس." data-en="You get shots of the sea from above and below in one trip. Press the lens against the glass to reduce reflections.">لانه بعطيك صور للبحر من جوا ومن برا بنفس الرحلة. لصق العدسة بالزجاج بخفف الانعكاس.</span></p>
        <div class="meta"><span data-ar="حسب مواعيد الرحلة" data-en="Operator schedule">حسب مواعيد الرحلة</span><span data-ar="بتتفرج من القارب" data-en="Viewing from the boat">بتتفرج من القارب</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1MaCHKnBzQvLRmZC1B-9T7LB-LYbZT6PU" alt="غطس خفيف فوق المرجان"></div>
      <div class="spot-info">
        <h4 data-ar="الغطس الخفيف فوق المرجان" data-en="Snorkeling over Coral Reefs">الغطس الخفيف فوق المرجان</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="بنظارة غطس وسنوركل بتشوف الوان المرجان والاسماك من سطح المي. احلى اماكنه على الساحل الجنوبي ومحمية العقبة البحرية، والاحسن تروح مع مركز مرخص." data-en="With a mask and snorkel you can see coral and fish from the surface. The best sites are on the south coast and Aqaba Marine Reserve, ideally with a licensed center.">بنظارة غطس وسنوركل بتشوف الوان المرجان والاسماك من سطح المي. احلى اماكنه على الساحل الجنوبي ومحمية العقبة البحرية، والاحسن تروح مع مركز مرخص.</p>
        <p class="why"><strong data-ar="ليش تجربه؟" data-en="Why choose it?">ليش تجربه؟</strong> <span data-ar="لانه بعطيك لون البحر الحقيقي تحت المي. استخدم كاميرا او غلاف مقاوم للمي، وما تلمس المرجان ولا توقف عليه." data-en="It shows the sea's true colors underwater. Use a waterproof camera or housing, and never touch or stand on coral.">لانه بعطيك لون البحر الحقيقي تحت المي. استخدم كاميرا او غلاف مقاوم للمي، وما تلمس المرجان ولا توقف عليه.</span></p>
        <div class="meta"><span data-ar="مع ناس مختصين" data-en="With an approved operator">مع ناس مختصين</span><span data-ar="تصوير تحت المي" data-en="Underwater photography">تصوير تحت المي</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1qNMs1fBxKCyu6xv5UJB047hi3MUKiqYF" alt="مشي على الشط"></div>
      <div class="spot-info">
        <h4 data-ar="مشوار على شط الغندور" data-en="Walking Along Al-Ghandour Shore">مشوار على شط الغندور</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="امشي على طول خط المي وراقب كيف بتغير لون البحر مع كل خطوة وزاوية. نشاط بسيط بدون تجهيزات وبتلاقي فيه لقطات هادية." data-en="Walk along the waterline and notice how the sea's color shifts with each step and angle. A simple, gear-free activity full of calm shots.">امشي على طول خط المي وراقب كيف بتغير لون البحر مع كل خطوة وزاوية. نشاط بسيط بدون تجهيزات وبتلاقي فيه لقطات هادية.</p>
        <p class="why"><strong data-ar="ليش تجربه؟" data-en="Why choose it?">ليش تجربه؟</strong> <span data-ar="لانه بساعدك تلاقي احسن زاوية قبل ما تبلش التصوير الجدي. صور الناس من مسافة تحترم خصوصيتهم." data-en="It helps you find the best angle before serious shooting. Photograph people from a distance that respects their privacy.">لانه بساعدك تلاقي احسن زاوية قبل ما تبلش التصوير الجدي. صور الناس من مسافة تحترم خصوصيتهم.</span></p>
        <div class="meta"><span data-ar="الصبح او المغرب" data-en="Morning or sunset">الصبح او المغرب</span><span data-ar="دور على زوايا" data-en="Scouting angles">دور على زوايا</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1h62rNhqMeJxVKcLddnrR1CRBSi9MH8Lr" alt="سطح البحر الناعم"></div>
      <div class="spot-info">
        <h4 data-ar="صور حركة المي بتعريض طويل" data-en="Long-Exposure Water Photography">صور حركة المي بتعريض طويل</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="بحامل ثلاثي وسرعة غالق بطيئة بتقدر تخلي الموج يبين ناعم مثل الضباب. بزبط اكتر قبل المغرب او مع فلتر ND بالنهار." data-en="With a tripod and slow shutter, waves turn smooth like mist. It works best near sunset or with an ND filter during the day.">بحامل ثلاثي وسرعة غالق بطيئة بتقدر تخلي الموج يبين ناعم مثل الضباب. بزبط اكتر قبل المغرب او مع فلتر ND بالنهار.</p>
        <p class="why"><strong data-ar="ليش تجربه؟" data-en="Why choose it?">ليش تجربه؟</strong> <span data-ar="لانه بعطيك صور فنية مختلفة للبحر نفسه، ومناسب لكاميرات سوني بوضع التحكم اليدوي." data-en="It creates artistic images of the same sea, and suits Sony cameras in manual mode.">لانه بعطيك صور فنية مختلفة للبحر نفسه، ومناسب لكاميرات سوني بوضع التحكم اليدوي.</span></p>
        <div class="meta"><span data-ar="قبل المغرب" data-en="Near sunset">قبل المغرب</span><span data-ar="حامل ثلاثي وفلتر ND" data-en="Tripod and ND filter">حامل ثلاثي وفلتر ND</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1Ekmn-e8B5PQL_esnyRxJgs7MuqNMpAKf" alt="مي فيروزية صافية"></div>
      <div class="spot-info">
        <h4 data-ar="صور الوان المي جنب الشط" data-en="Photographing Shallow Water Colors">صور الوان المي جنب الشط</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="المي اللي مش غميقة بتبين فيروزية وشفافة لما تكون الشمس عالية. استخدم فلتر استقطاب (CPL) عشان تشيل لمعة السطح وتبين اللون تحت." data-en="Shallow water looks turquoise and clear when the sun is high. Use a polarizing (CPL) filter to cut surface glare and reveal color beneath.">المي اللي مش غميقة بتبين فيروزية وشفافة لما تكون الشمس عالية. استخدم فلتر استقطاب (CPL) عشان تشيل لمعة السطح وتبين اللون تحت.</p>
        <p class="why"><strong data-ar="ليش تجربه؟" data-en="Why choose it?">ليش تجربه؟</strong> <span data-ar="لانه هو حرفيا &quot;لون البحر&quot;، الفكرة الاساسية للحملة." data-en="It is literally &quot;the color of the sea&quot;, the campaign's core idea.">لانه هو حرفيا "لون البحر"، الفكرة الاساسية للحملة.</span></p>
        <div class="meta"><span data-ar="اخر الصبح" data-en="Late morning">اخر الصبح</span><span data-ar="فلتر استقطاب" data-en="Polarizing filter">فلتر استقطاب</span></div>
      </div>
    </div>

    <div class="cta-section">
      <a class="btn" onclick="go('times')" data-ar="شوف وقت التصوير" data-en="See Photo Times">شوف وقت التصوير</a>
    </div>
  </section>

  <!-- الصفحة 4: احسن وقت للتصوير -->
  <section id="page-times" class="page">
    <div style="text-align:center; margin:2rem 0;">
      <h1 data-ar="احسن وقت تصور فيه البحر" data-en="Best Times to Shoot the Sea">احسن وقت تصور فيه البحر</h1>
      <p class="lead" style="margin:0.8rem auto 0;" data-ar="لون البحر بتغير مع الضوء. هاي احسن 5 اوقات لتصوير المي بشط الغندور." data-en="The sea's color changes with the light. These are the 5 best times to shoot the water at Al-Ghandour Beach.">لون البحر بتغير مع الضوء. هاي احسن 5 اوقات لتصوير المي بشط الغندور.</p>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1v6bzNnhwKV2xUjWIhUl3NRs5Z85VhJzK" alt="البحر الهادئ صباحا"></div>
      <div class="spot-info">
        <h4 data-ar="وقت طلوع الشمس" data-en="Sunrise">وقت طلوع الشمس</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="الشمس بتطلع من ورا جبال العقبة، فبتوصل للمي بعد الشروق بشوي. البحر بكون غالبا هادي والشط فاضي، والسما بتنعكس على سطح المي." data-en="The sun rises behind Aqaba's mountains, so it reaches the water a little after sunrise. The sea is often calm and the beach empty, with the sky mirrored on the surface.">الشمس بتطلع من ورا جبال العقبة، فبتوصل للمي بعد الشروق بشوي. البحر بكون غالبا هادي والشط فاضي، والسما بتنعكس على سطح المي.</p>
        <p class="why"><strong data-ar="ليش هالوقت حلو؟" data-en="Why is this a good time?">ليش هالوقت حلو؟</strong> <span data-ar="لان المي الهادية بتعطي انعكاسات ناعمة والوان باستيل على البحر والجبال المقابلة." data-en="Calm water gives soft reflections and pastel tones on the sea and the mountains opposite.">لان المي الهادية بتعطي انعكاسات ناعمة والوان باستيل على البحر والجبال المقابلة.</span></p>
        <div class="meta"><span data-ar="وقت الطلوع وبعده بشوي" data-en="Sunrise and shortly after">وقت الطلوع وبعده بشوي</span><span data-ar="بحر هادي وانعكاسات" data-en="Calm sea and reflections">بحر هادي وانعكاسات</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1MaCHKnBzQvLRmZC1B-9T7LB-LYbZT6PU" alt="مياه فيروزية تحت شمس النهار"></div>
      <div class="spot-info">
        <h4 data-ar="اخر الصبح" data-en="Late Morning">اخر الصبح</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="لما الشمس تعلى، الضوء بنزل عالمي وبيبين لون الفيروزي والازرق بوضوح، خصوصا بالمي اللي مش غميقة قرب الشط." data-en="As the sun climbs, light penetrates the water and reveals clear turquoise and blue, especially in shallow water near shore.">لما الشمس تعلى، الضوء بنزل عالمي وبيبين لون الفيروزي والازرق بوضوح، خصوصا بالمي اللي مش غميقة قرب الشط.</p>
        <p class="why"><strong data-ar="ليش هالوقت حلو؟" data-en="Why is this a good time?">ليش هالوقت حلو؟</strong> <span data-ar="لانه احسن وقت يبين &quot;لون البحر&quot; الحقيقي. استخدم فلتر استقطاب لتشيل اللمعة." data-en="It best shows the sea's true color. Use a polarizer to remove glare.">لانه احسن وقت يبين "لون البحر" الحقيقي. استخدم فلتر استقطاب لتشيل اللمعة.</span></p>
        <div class="meta"><span data-ar="من 9 الصبح لقبل الظهر تقريبا" data-en="Roughly 9am to before noon">من 9 الصبح لقبل الظهر تقريبا</span><span data-ar="فيروزي واضح" data-en="Clear turquoise">فيروزي واضح</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1MaCHKnBzQvLRmZC1B-9T7LB-LYbZT6PU" alt="موج البحر بعد الظهر"></div>
      <div class="spot-info">
        <h4 data-ar="اخر العصر" data-en="Late Afternoon">اخر العصر</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="الشمس بتنزل ناحية الغرب فوق الخليج، والضوء بصير جانبي على الموج والقوارب، فبتبين تفاصيل سطح المي والظلال." data-en="The sun drops west over the gulf, and side light falls on the waves and boats, revealing water texture and shadows.">الشمس بتنزل ناحية الغرب فوق الخليج، والضوء بصير جانبي على الموج والقوارب، فبتبين تفاصيل سطح المي والظلال.</p>
        <p class="why"><strong data-ar="ليش هالوقت حلو؟" data-en="Why is this a good time?">ليش هالوقت حلو؟</strong> <span data-ar="لان الضوء الجانبي بعطي عمق وملمس للموج بدل ما يبين البحر مسطح." data-en="Side light gives depth and texture to the waves instead of making the sea look flat.">لان الضوء الجانبي بعطي عمق وملمس للموج بدل ما يبين البحر مسطح.</span></p>
        <div class="meta"><span data-ar="قبل المغرب بساعتين تقريبا" data-en="About two hours before sunset">قبل المغرب بساعتين تقريبا</span><span data-ar="ملمس الموج" data-en="Wave texture">ملمس الموج</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1qNMs1fBxKCyu6xv5UJB047hi3MUKiqYF" alt="ضوء ذهبي على سطح البحر"></div>
      <div class="spot-info">
        <h4 data-ar="الساعة الذهبية" data-en="Golden Hour">الساعة الذهبية</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="قبل الغروب بساعة تقريبا، الضوء بصير دافي وناعم وخط ذهبي بلمع على المي من الافق لحد الشط." data-en="About an hour before sunset, the light turns warm and soft, and a golden path shimmers on the water from horizon to shore.">قبل الغروب بساعة تقريبا، الضوء بصير دافي وناعم وخط ذهبي بلمع على المي من الافق لحد الشط.</p>
        <p class="why"><strong data-ar="ليش هالوقت حلو؟" data-en="Why is this a good time?">ليش هالوقت حلو؟</strong> <span data-ar="لان الشمس بتكون قدامك فوق البحر، فبتقدر تصور القوارب والموج كظلال (سيلويت) على خلفية ذهبية." data-en="The sun sits in front of you over the sea, letting you shoot boats and waves as silhouettes against gold.">لان الشمس بتكون قدامك فوق البحر، فبتقدر تصور القوارب والموج كظلال (سيلويت) على خلفية ذهبية.</span></p>
        <div class="meta"><span data-ar="الساعة اللي قبل المغرب" data-en="The hour before sunset">الساعة اللي قبل المغرب</span><span data-ar="خط ذهبي على المي" data-en="Golden path on water">خط ذهبي على المي</span></div>
      </div>
    </div>

    <div class="spot-row">
      <div class="spot-thumb"><img src="https://lh3.googleusercontent.com/d/1h62rNhqMeJxVKcLddnrR1CRBSi9MH8Lr" alt="افق البحر بعد الغروب"></div>
      <div class="spot-info">
        <h4 data-ar="وقت المغرب والساعة الزرقاء" data-en="Sunset and Blue Hour">وقت المغرب والساعة الزرقاء</h4>
        <p style="margin:0.2rem 0 0; font-size:0.9rem;" data-ar="الشمس بتغيب ورا الجبال المقابلة، والسما بتتحول من البرتقالي للوردي وبعدين للازرق الغامق، والمي بتعكس كل هالالوان." data-en="The sun sets behind the mountains opposite, and the sky shifts from orange to pink to deep blue, with the water reflecting every shade.">الشمس بتغيب ورا الجبال المقابلة، والسما بتتحول من البرتقالي للوردي وبعدين للازرق الغامق، والمي بتعكس كل هالالوان.</p>
        <p class="why"><strong data-ar="ليش هالوقت حلو؟" data-en="Why is this a good time?">ليش هالوقت حلو؟</strong> <span data-ar="لان الوان البحر بتتغير كل دقيقة. خليك بعد الغروب 20 دقيقة للساعة الزرقاء، واستخدم حامل ثلاثي." data-en="The sea's colors change every minute. Stay 20 minutes after sunset for blue hour, and use a tripod.">لان الوان البحر بتتغير كل دقيقة. خليك بعد الغروب 20 دقيقة للساعة الزرقاء، واستخدم حامل ثلاثي.</span></p>
        <div class="meta"><span data-ar="من المغرب لاول العتمة" data-en="Sunset to early dusk">من المغرب لاول العتمة</span><span data-ar="الوان السما على المي" data-en="Sky colors on water">الوان السما على المي</span></div>
      </div>
    </div>

    <p class="lead" style="margin:1.2rem auto 0; text-align:center;" data-ar="انتبه: وقت طلوع الشمس والمغرب بتغير على مدار السنة. شيك عالوقت يوم التصوير بالغندور، وراقب الهوا لانه باثر على هدوء المي." data-en="Note: Sunrise and sunset times change through the year. Check the times on your shoot day at Al-Ghandour, and watch the wind, as it affects how calm the water is.">انتبه: وقت طلوع الشمس والمغرب بتغير على مدار السنة. شيك عالوقت يوم التصوير بالغندور، وراقب الهوا لانه باثر على هدوء المي.</p>

    <div class="cta-section">
      <a class="btn" onclick="go('contact')" data-ar="احكي معنا" data-en="Contact Us">احكي معنا</a>
    </div>
  </section>

  <!-- الصفحة 5: التواصل -->
  <section id="page-contact" class="page">
    <div style="text-align:center; margin:2rem 0;">
      <h1 data-ar="احكي معنا" data-en="Contact Us">احكي معنا</h1>
      <p class="lead" style="margin:0.8rem auto 0;" data-ar="عندك سؤال عن التصوير بالغندور؟ بدك تشاركنا صورة للبحر؟ ابعتلنا رسالة وبنرد عليك." data-en="Have a question about shooting at Al-Ghandour? Want to share a sea photo? Send us a message and we'll reply.">عندك سؤال عن التصوير بالغندور؟ بدك تشاركنا صورة للبحر؟ ابعتلنا رسالة وبنرد عليك.</p>
    </div>

    <div class="contact-wrap">
      <form class="form" id="contactForm" action="https://formsubmit.co/rayanemad20091988@gmail.com" method="POST">
        <input type="hidden" name="_subject" value="رسالة جديدة من موقع العقبة: لون البحر">
        <input type="hidden" name="_template" value="table">
        <input type="text" name="_honey" style="display:none" tabindex="-1" autocomplete="off" aria-hidden="true">

        <div class="form-row">
          <div class="form-group">
            <label for="name" data-ar="الاسم" data-en="Name">الاسم</label>
            <input type="text" id="name" name="name" required autocomplete="name" data-ph-ar="اسمك" data-ph-en="Your name" placeholder="اسمك">
          </div>
          <div class="form-group">
            <label for="email" data-ar="الايميل" data-en="Email">الايميل</label>
            <input type="email" id="email" name="email" required autocomplete="email" data-ph-ar="you@example.com" data-ph-en="you@example.com" placeholder="you@example.com">
          </div>
        </div>

        <div class="form-group">
          <label for="type" data-ar="شو نوع رسالتك؟" data-en="Message Type">شو نوع رسالتك؟</label>
          <select id="type" name="type" required>
            <option value="" data-ar="اختار..." data-en="Choose...">اختار...</option>
            <option value="سؤال" data-ar="سؤال" data-en="Inquiry">سؤال</option>
            <option value="في مشكلة" data-ar="في مشكلة" data-en="Report a Problem">في مشكلة</option>
            <option value="اقتراح" data-ar="اقتراح" data-en="Suggestion">اقتراح</option>
            <option value="بدي اشارك صورة للبحر" data-ar="بدي اشارك صورة للبحر" data-en="Share a Sea Photo">بدي اشارك صورة للبحر</option>
          </select>
        </div>

        <div class="form-group">
          <label for="subject" data-ar="عن شو الرسالة؟" data-en="Subject">عن شو الرسالة؟</label>
          <input type="text" id="subject" name="subject" data-ph-ar="عنوان قصير" data-ph-en="Message subject" placeholder="عنوان قصير">
        </div>

        <div class="form-group">
          <label for="message" data-ar="الرسالة" data-en="Message">الرسالة</label>
          <textarea id="message" name="message" required data-ph-ar="احكيلنا شو بدك..." data-ph-en="Tell us what you need..." placeholder="احكيلنا شو بدك..."></textarea>
        </div>

        <button type="submit" class="btn" id="submitBtn" data-ar="ابعت" data-en="Send">ابعت</button>
      </form>

      <div class="contact-info">
        <h3 data-ar="بدك توصلنا مباشرة؟" data-en="Want to reach us directly?">بدك توصلنا مباشرة؟</h3>
        <p data-ar="الايميل:" data-en="Email:">الايميل:</p>
        <p><a href="mailto:rayanemad20091988@gmail.com?subject=%D8%B1%D8%B3%D8%A7%D9%84%D8%A9%20%D9%85%D9%86%20%D9%85%D9%88%D9%82%D8%B9%20%D8%A7%D9%84%D8%B9%D9%82%D8%A8%D8%A9">rayanemad20091988@gmail.com</a></p>
        <p data-ar="اذا الفورم ما اشتغل، اكبس على الايميل وابعتلنا من تطبيق الايميل عندك." data-en="If the form does not work, use the email link to write directly from your mail app.">اذا الفورم ما اشتغل، اكبس على الايميل وابعتلنا من تطبيق الايميل عندك.</p>
      </div>
    </div>
  </section>

</main>

<footer class="footer">
  <div class="footer-inner">
    <div class="footer-brand">
      <h4 data-ar="العقبة: لون البحر" data-en="Aqaba: The Color of the Sea">العقبة: لون البحر</h4>
      <div class="footer-sponsor">
<img src="https://drive.google.com/thumbnail?id=1fh6udRehBQNxjkgWKEkWj3e-fnypPNHD&sz=w400"
     alt="Sony" class="sponsor-logo"
     style="height:105px; width:auto; object-fit:contain;">
        <p data-ar="برعاية شركة سوني – تصوير شط الغندور – مشروع BTEC" data-en="Sponsored by Sony – Al-Ghandour Beach Shoot – BTEC Project">برعاية شركة سوني – تصوير شط الغندور – مشروع BTEC</p>
      </div>
    </div>
    <div class="footer-links">
      <a onclick="go('home')" data-ar="الرئيسية" data-en="Home">الرئيسية</a>
      <a onclick="go('places')" data-ar="نقاط التصوير" data-en="Photo Spots">نقاط التصوير</a>
      <a onclick="go('activities')" data-ar="نشاطات بالبحر" data-en="Sea Activities">نشاطات بالبحر</a>
      <a onclick="go('times')" data-ar="وقت التصوير" data-en="Photo Times">وقت التصوير</a>
      <a onclick="go('contact')" data-ar="احكي معنا" data-en="Contact">احكي معنا</a>
    </div>
  </div>
  <div class="footer-bottom">
    <span data-ar="الوحدة A1: تطوير المهارات – BTEC International Level 3" data-en="Unit A1: Developing Skills – BTEC International Level 3">الوحدة A1: تطوير المهارات – BTEC International Level 3</span>
  </div>
</footer>

<script>
let currentLang = 'ar';
try { currentLang = localStorage.getItem('lang') || 'ar'; } catch (e) {}

function applyLang(lang) {
  currentLang = lang;
  document.documentElement.lang = lang;
  document.documentElement.dir = lang === 'ar' ? 'rtl' : 'ltr';
  document.documentElement.setAttribute('data-lang', lang);
  try { localStorage.setItem('lang', lang); } catch (e) {}

  document.querySelectorAll('[data-' + lang + ']').forEach(el => {
    el.textContent = el.getAttribute('data-' + lang);
  });

  document.querySelectorAll('[data-ph-' + lang + ']').forEach(el => {
    el.placeholder = el.getAttribute('data-ph-' + lang);
  });

  document.getElementById('langText').textContent = lang === 'ar' ? 'English' : 'عربي';
}

function toggleLang() {
  applyLang(currentLang === 'ar' ? 'en' : 'ar');
}

function go(pageId) {
  if (!document.getElementById('page-' + pageId)) pageId = 'home';
  document.querySelectorAll('.page').forEach(p => p.classList.toggle('active', p.id === 'page-' + pageId));
  document.querySelectorAll('[data-nav]').forEach(a => {
    const isActive = a.getAttribute('data-nav') === pageId;
    a.classList.toggle('active', isActive);
    if (isActive) a.setAttribute('aria-current', 'page'); else a.removeAttribute('aria-current');
  });
  try { history.pushState(null, '', '#' + pageId); } catch (e) {}
  window.scrollTo({ top: 0, behavior: 'smooth' });
}

document.querySelectorAll('[data-nav], .footer-links a').forEach(a => {
  a.setAttribute('tabindex', '0');
  a.setAttribute('role', 'link');
  a.addEventListener('keydown', e => { if (e.key === 'Enter') a.click(); });
});

window.addEventListener('DOMContentLoaded', () => {
  applyLang(currentLang);
  const hash = location.hash.replace('#', '') || 'home';
  go(hash);
});

window.addEventListener('popstate', () => {
  const hash = location.hash.replace('#', '') || 'home';
  go(hash);
});
</script>

</body>
</html>
