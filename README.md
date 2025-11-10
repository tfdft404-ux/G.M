
<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>G.M. Business</title>
  <meta name="description" content="G.M. Business — professional services for modern businesses. Reliable, fast, and friendly." />
  <meta name="theme-color" content="#0f172a" />
  <meta property="og:title" content="G.M. Business" />
  <meta property="og:description" content="Professional services for modern businesses." />
  <meta property="og:type" content="website" />
  <meta property="og:image" content="https://dummyimage.com/1200x630/0f172a/ffffff&text=G.M.+Business" />
  <meta property="og:url" content="https://your-username.github.io/gm-business/" />
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Crect width='100' height='100' fill='%230f172a'/%3E%3Ctext x='50' y='58' font-size='52' text-anchor='middle' fill='white' font-family='Arial, Helvetica, sans-serif'%3EGM%3C/text%3E%3C/svg%3E" />
  <style>
    :root{
      --bg:#0f172a;/* slate-900 */
      --ink:#0b1220;/* deep text */
      --card:#101828; /* dark card */
      --text:#0f172a; /* heading */
      --muted:#475569; /* slate-600 */
      --brand:#2563eb; /* blue-600 */
      --brand-2:#22c55e; /* green-500 */
      --surface:#ffffff;
      --soft:#f1f5f9; /* slate-100 */
    }
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial,sans-serif;color:#0f172a;background:#ffffff}
    a{color:var(--brand);text-decoration:none}
    .container{max-width:1120px;margin:0 auto;padding:0 18px}
    header{position:sticky;top:0;background:#fff;border-bottom:1px solid #e2e8f0;z-index:50}
    .nav{display:flex;align-items:center;justify-content:space-between;padding:14px 0}
    .brand{display:flex;align-items:center;gap:10px;font-weight:800;letter-spacing:.5px}
    .brand-logo{width:36px;height:36px;border-radius:10px;display:grid;place-items:center;background:#0f172a;color:#fff;font-weight:900}
    .navlinks{display:flex;gap:18px}
    .navlinks a{color:#0f172a;font-weight:600;opacity:.8}
    .navlinks a:hover{opacity:1}
    .hamb{display:none}.hero{padding:80px 0;background:linear-gradient(180deg,#ffffff, #f8fafc)}
.hero-grid{display:grid;grid-template-columns:1.1fr .9fr;gap:32px;align-items:center}
.eyebrow{display:inline-block;background:#e0f2fe;color:#0369a1;font-weight:700;padding:6px 10px;border-radius:999px;font-size:12px;letter-spacing:.3px}
h1{font-size:44px;line-height:1.1;margin:14px 0 14px}
.lead{font-size:18px;color:#475569;max-width:56ch}
.cta{display:flex;gap:12px;margin-top:18px;flex-wrap:wrap}
.btn{padding:12px 18px;border-radius:14px;border:1px solid #0f172a15;font-weight:700}
.btn.primary{background:var(--brand);color:#fff;border-color:transparent}
.btn.secondary{background:#ffffff;color:#0f172a}
.card{background:#fff;border:1px solid #e2e8f0;border-radius:16px;box-shadow:0 2px 6px rgba(2,6,12,.04)}

.features{padding:56px 0}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.feature{padding:22px}
.feature h3{margin:6px 0 6px}
.muted{color:var(--muted)}

.about{padding:56px 0;background:#0f172a;color:#e2e8f0}
.about .grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.about h2{margin-top:0;color:#fff}
.about .card{background:#0b1220;border-color:#111827}

.testimonials{padding:56px 0}
.t-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.quote{padding:22px}

.contact{padding:56px 0;background:#f8fafc}
form{display:grid;gap:12px}
input, textarea{padding:12px 14px;border-radius:12px;border:1px solid #cbd5e1;font:inherit}
textarea{min-height:120px}

footer{padding:24px 0;border-top:1px solid #e2e8f0;color:#475569}

@media(max-width:900px){
  .hero-grid{grid-template-columns:1fr}
  .grid3{grid-template-columns:1fr 1fr}
  .t-grid{grid-template-columns:1fr}
  .about .grid{grid-template-columns:1fr}
}
@media(max-width:640px){
  .navlinks{display:none}
  .hamb{display:block}
  .grid3{grid-template-columns:1fr}
  h1{font-size:36px}
}
/* mobile menu */
.mobileMenu{display:none;position:fixed;inset:0;background:#ffffff;z-index:60;padding:18px}
.mobileMenu.open{display:block}
.mobileMenu a{display:block;padding:14px 8px;border-bottom:1px solid #e2e8f0;color:#0f172a;font-weight:600}
  /* Mobile bottom tab bar */
@media(max-width:640px){
  body{padding-bottom:74px} /* keep content above the tab bar */
  .tabbar{position:fixed;left:0;right:0;bottom:0;height:64px;background:#ffffff;border-top:1px solid #e2e8f0;display:flex;justify-content:space-around;align-items:center;z-index:80}
  .tabbar a{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:4px;font-size:12px;color:#475569;font-weight:600}
  .tabbar a .icon{font-size:18px;line-height:1}
  .tabbar a.active{color:var(--brand)}
}

  </style>
  <script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Organization",
    "name": "G.M. Business",
    "url": "https://your-username.github.io/gm-business/",
    "logo": "https://your-username.github.io/gm-business/favicon.svg",
    "sameAs": ["https://facebook.com/", "https://www.linkedin.com/"]
  }
  </script>
</head>
<body>
  <script>
(function(){if(!window.chatbase||window.chatbase("getState")!=="initialized"){window.chatbase=(...arguments)=>{if(!window.chatbase.q){window.chatbase.q=[]}window.chatbase.q.push(arguments)};window.chatbase=new Proxy(window.chatbase,{get(target,prop){if(prop==="q"){return target.q}return(...args)=>target(prop,...args)}})}const onLoad=function(){const script=document.createElement("script");script.src="https://www.chatbase.co/embed.min.js";script.id="rSlLptONm60SHsnNp_rdx";script.domain="www.chatbase.co";document.body.appendChild(script)};if(document.readyState==="complete"){onLoad()}else{window.addEventListener("load",onLoad)}})();
</script>
  <header>
    <div class="container nav">
      <a href="#" class="brand" aria-label="G.M. Business home">
        <span class="brand-logo">GM</span>
        <span>G.M. Business</span>
      </a>
      <nav class="navlinks" aria-label="Primary">
        <a href="#services">Services</a>
        <a href="#about">About</a>
        <a href="#testimonials">Testimonials</a>
        <a href="#contact">Contact</a>
      </nav>
      <button class="hamb" aria-label="Open menu" onclick="document.getElementById('mnav').classList.add('open')">☰</button>
    </div>
    <div id="mnav" class="mobileMenu" aria-hidden="true">
      <div class="container" style="display:flex;justify-content:space-between;align-items:center;gap:12px">
        <strong>G.M. Business</strong>
        <button class="btn" onclick="document.getElementById('mnav').classList.remove('open')">Close ✕</button>
      </div>
      <nav class="container" style="margin-top:8px">
        <a href="#services" onclick="mclose()">Services</a>
        <a href="#about" onclick="mclose()">About</a>
        <a href="#testimonials" onclick="mclose()">Testimonials</a>
        <a href="#contact" onclick="mclose()">Contact</a>
      </nav>
    </div>
    <script>
      function mclose(){document.getElementById('mnav').classList.remove('open');}
    </script>
  </header>  <main id="home">
    <section class="hero">
      <div class="container hero-grid">
        <div>
          <span class="eyebrow">Welcome to G.M. Business</span>
          <h1>We help your business grow faster.</h1>
          <p class="lead">From strategy and branding to websites and ads—our team delivers results you can measure. Friendly support, clear pricing, and quick turnaround.</p>
          <div class="cta">
            <a class="btn primary" href="#contact">Get a free quote</a>
            <a class="btn secondary" href="#services">See our services</a>
          </div>
          <p class="muted" style="margin-top:10px">⚡ Fast delivery · 🌍 Work worldwide · 💬 English / বাংলা support</p>
        </div>
        <div class="card" style="padding:18px">
          <img src="https://dummyimage.com/800x520/f1f5f9/0f172a&text=Your+Project+Here" alt="Project showcase" style="width:100%;border-radius:12px"/>
          <div class="muted" style="margin-top:8px">Recent work — a modern business landing page with SEO & analytics.</div>
        </div>
      </div>
    </section><section id="services" class="features">
  <div class="container">
    <h2 style="margin:0 0 12px">Our Services</h2>
    <p class="muted" style="margin:0 0 22px">Pick a plan or request a custom package. Clear scope, fixed price.</p>
    <div class="grid3">
      <article class="card feature">
        <h3>Website Design</h3>
        <p class="muted">Clean, responsive websites with fast load time and great UX.</p>
      </article>
      <article class="card feature">
        <h3>Branding</h3>
        <p class="muted">Logos, color systems, social media kits—consistent and memorable.</p>
      </article>
      <article class="card feature">
        <h3>SEO & Analytics</h3>
        <p class="muted">On‑page SEO, sitemap, schema, and simple dashboards you can read.</p>
      </article>
      <article class="card feature">
        <h3>E‑commerce Setup</h3>
        <p class="muted">Start selling with Shopify/WooCommerce and payment integration.</p>
      </article>
      <article class="card feature">
        <h3>Social Ads</h3>
        <p class="muted">Facebook/Instagram/Google Ads setup, creatives, and reporting.</p>
      </article>
      <article class="card feature">
        <h3>Care & Support</h3>
        <p class="muted">Monthly updates, backups, and quick fixes on request.</p>
      </article>
    </div>
  </div>
</section>

<section id="about" class="about">
  <div class="container grid">
    <div>
      <h2>About G.M. Business</h2>
      <p>We’re a small, dedicated team that treats your business like our own. With 5+ years of experience across design, development, and marketing, we focus on outcomes—not buzzwords.</p>
      <ul>
        <li>✅ Transparent pricing & scope</li>
        <li>✅ 7‑day turnaround on most landing pages</li>
        <li>✅ English & Bangla communication</li>
      </ul>
    </div>
    <div class="card">
      <div class="quote">
        <p style="font-style:italic">“G.M. built our site in a week and we saw 2× more leads within a month.”</p>
        <p class="muted">— Happy Client, Dhaka</p>
      </div>
    </div>
  </div>
</section>

<section id="testimonials" class="testimonials">
  <div class="container">
    <h2 style="margin:0 0 12px">What clients say</h2>
    <div class="t-grid">
      <article class="card quote">
        <p>“Professional, clear process, and beautiful design. Highly recommended.”</p>
        <p class="muted">— Arif, Small Business Owner</p>
      </article>
      <article class="card quote">
        <p>“They handled everything—domain, hosting, SEO—so I could focus on work.”</p>
        <p class="muted">— Maria, Consultant</p>
      </article>
      <article class="card quote">
        <p>“Fast replies and friendly support in Bangla. Great experience!”</p>
        <p class="muted">— Sazzad, Entrepreneur</p>
      </article>
    </div>
  </div>
</section>

<section id="contact" class="contact">
  <div class="container">
    <h2 style="margin:0 0 12px">Contact us</h2>
    <p class="muted" style="margin:0 0 18px">Tell us about your project. We’ll get back within 24 hours.</p>
    <div class="card" style="padding:18px">
      <!-- Replace the action URL with your Formspree endpoint to receive emails -->
      <form action="https://formspree.io/f/your-id" method="POST">
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:12px">
          <label>
            <span>Name</span>
            <input name="name" required />
          </label>
          <label>
            <span>Email</span>
            <input name="email" type="email" required />
          </label>
        </div>
        <label>
          <span>Project details</span>
          <textarea name="message" placeholder="Tell us what you need…" required></textarea>
        </label>
        <button class="btn primary" type="submit">Send message</button>
      </form>
      <p class="muted" style="margin-top:10px">Or email us: <a href="mailto:hello@gm-business.com">hello@gm-business.com</a></p>
    </div>
  </div>
</section>

  </main>  <footer>
    <div class="container" style="display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap">
      <p>© <span id="y"></span> G.M. Business. All rights reserved.</p>
      <p class="muted">Built with ❤️ on GitHub Pages.</p>
    </div>
  </footer>  <!-- Mobile Bottom Tab Bar -->  <nav class="tabbar" role="navigation" aria-label="Mobile tabs">
    <a href="#home" data-target="home" class="active"><span class="icon">🏠</span>Home</a>
    <a href="#services" data-target="services"><span class="icon">🧰</span>Services</a>
    <a href="#about" data-target="about"><span class="icon">👥</span>About</a>
    <a href="#contact" data-target="contact"><span class="icon">✉️</span>Contact</a>
  </nav>  <script>
    document.getElementById('y').textContent = new Date().getFullYear();
  </script></body>
</html>
