<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>CATARINK – Location Auto Nador</title>

  <!-- Font -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg:#070707;
      --bg2:#0d0d0d;
      --text:#ffffff;
      --muted:#bdbdbd;
      --muted2:#8c8c8c;
      --line:rgba(255,255,255,.08);
      --glass:rgba(0,0,0,.55);
      --shadow: 0 18px 50px rgba(0,0,0,.6);
      --radius:22px;
    }

    *{margin:0;padding:0;box-sizing:border-box;font-family:"Inter",system-ui,Arial;}
    html{scroll-behavior:smooth;}
    body{
      background: radial-gradient(1200px 600px at 70% -10%, rgba(255,255,255,.06), transparent 60%),
                  radial-gradient(900px 500px at 10% 20%, rgba(255,255,255,.05), transparent 60%),
                  var(--bg);
      color:var(--text);
      overflow-x:hidden;
    }

    /* ===== NAV ===== */
    header{
      position:fixed;
      top:0;left:0;right:0;
      z-index:9999;
      padding:16px 18px;
      display:flex;
      align-items:center;
      justify-content:space-between;
      background: linear-gradient(to bottom, rgba(0,0,0,.72), rgba(0,0,0,.25));
      backdrop-filter: blur(14px);
      border-bottom:1px solid var(--line);
    }
    .brand{
      display:flex;align-items:center;gap:10px;
      letter-spacing:2px;
      font-weight:600;
      font-size:14px;
      text-transform:uppercase;
    }
    .dot{
      width:10px;height:10px;border-radius:50%;
      background: rgba(255,255,255,.9);
      box-shadow: 0 0 25px rgba(255,255,255,.35);
    }
    nav{
      display:flex;align-items:center;gap:14px;
    }
    nav a{
      color:var(--muted);
      text-decoration:none;
      font-size:12px;
      letter-spacing:1px;
      text-transform:uppercase;
      padding:10px 10px;
      border-radius:999px;
      transition:.25s;
    }
    nav a:hover{
      color:var(--text);
      background: rgba(255,255,255,.06);
    }

    /* ===== SECTIONS ===== */
    section{
      padding:110px 18px 70px;
      max-width:1100px;
      margin:auto;
    }

    /* ===== HERO PARALLAX ===== */
    .hero{
      min-height:100vh;
      display:flex;
      align-items:flex-end;
      padding:120px 18px 90px;
      position:relative;
      max-width:1200px;
    }
    .hero-bg{
      position:absolute;
      inset:0;
      z-index:-2;
      overflow:hidden;
      border-radius:0;
    }
    .hero-bg::before{
      content:"";
      position:absolute;
      inset:-30px;
      background:url("https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=1800&q=80")
        center/cover no-repeat;
      transform: scale(1.15);
      filter: grayscale(100%) contrast(1.05) brightness(.65);
      will-change: transform;
    }
    .hero-bg::after{
      content:"";
      position:absolute;
      inset:0;
      background: linear-gradient(to top, rgba(0,0,0,.92), rgba(0,0,0,.35) 55%, rgba(0,0,0,.85));
    }

    .hero-content{
      width:100%;
      display:grid;
      grid-template-columns: 1.4fr .6fr;
      gap:20px;
      align-items:end;
    }

    .hero-title{
      font-size:52px;
      font-weight:300;
      letter-spacing:1px;
      line-height:1.05;
      max-width:760px;
    }
    .hero-sub{
      margin-top:16px;
      color:var(--muted);
      max-width:520px;
      font-size:14px;
      line-height:1.7;
    }

    .hero-actions{
      display:flex;
      flex-direction:column;
      gap:12px;
      align-items:flex-end;
    }

    .btn{
      display:inline-flex;
      align-items:center;
      justify-content:center;
      gap:10px;
      padding:12px 14px;
      border-radius:999px;
      border:1px solid var(--line);
      background: rgba(255,255,255,.06);
      color:var(--text);
      text-decoration:none;
      font-size:13px;
      transition:.25s;
      width:100%;
      max-width:260px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
    }
    .btn:hover{
      transform: translateY(-2px);
      background: rgba(255,255,255,.1);
      border-color: rgba(255,255,255,.18);
    }
    .btn.primary{
      background: rgba(255,255,255,.92);
      color:#000;
      border-color: rgba(255,255,255,.9);
    }
    .btn.primary:hover{
      background: rgba(255,255,255,1);
    }

    /* ===== TITLES ===== */
    .kicker{
      font-size:12px;
      color:var(--muted2);
      letter-spacing:2px;
      text-transform:uppercase;
      margin-bottom:14px;
    }
    .section-title{
      font-size:34px;
      font-weight:300;
      line-height:1.1;
      margin-bottom:22px;
    }

    /* ===== CARDS GRID ===== */
    .grid{
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap:16px;
    }
    .card{
      grid-column: span 6;
      border:1px solid var(--line);
      border-radius: var(--radius);
      overflow:hidden;
      background: linear-gradient(180deg, rgba(255,255,255,.04), rgba(255,255,255,.02));
      box-shadow: var(--shadow);
      position:relative;
      transform: translateY(16px);
      opacity:0;
      filter: blur(10px);
      transition: transform .8s ease, opacity .8s ease, filter .8s ease;
    }
    .card.show{
      transform: translateY(0);
      opacity:1;
      filter: blur(0);
    }
    .media{
      position:relative;
      height:320px;
      overflow:hidden;
    }
    .media img{
      width:100%;
      height:100%;
      object-fit:cover;
      filter: grayscale(100%) contrast(1.05) brightness(.78);
      transform: scale(1.08);
      transition: transform 1.2s ease, filter 1.2s ease;
      will-change: transform;
    }
    .card:hover .media img{
      transform: scale(1.18);
      filter: grayscale(60%) contrast(1.05) brightness(.88);
    }
    .badge{
      position:absolute;
      top:14px;left:14px;
      padding:8px 10px;
      border-radius:999px;
      font-size:12px;
      border:1px solid var(--line);
      background: rgba(0,0,0,.55);
      backdrop-filter: blur(10px);
      color:var(--text);
    }
    .content{
      padding:18px;
    }
    .car-name{
      font-weight:400;
      font-size:16px;
      letter-spacing:1px;
    }
    .car-meta{
      margin-top:8px;
      color:var(--muted);
      font-size:13px;
      line-height:1.5;
    }
    .card-actions{
      display:flex;
      gap:10px;
      margin-top:14px;
      flex-wrap:wrap;
    }
    .mini{
      padding:10px 12px;
      border-radius:999px;
      border:1px solid var(--line);
      background: rgba(255,255,255,.06);
      color:var(--text);
      text-decoration:none;
      font-size:12px;
      transition:.25s;
    }
    .mini:hover{
      transform: translateY(-2px);
      background: rgba(255,255,255,.1);
    }

    /* ===== BOOKING FORM ===== */
    .panel{
      border:1px solid var(--line);
      border-radius: var(--radius);
      background: rgba(255,255,255,.03);
      padding:18px;
      box-shadow: var(--shadow);
      transform: translateY(16px);
      opacity:0;
      filter: blur(10px);
      transition: transform .8s ease, opacity .8s ease, filter .8s ease;
    }
    .panel.show{
      transform: translateY(0);
      opacity:1;
      filter: blur(0);
    }
    form{
      display:grid;
      grid-template-columns: repeat(12, 1fr);
      gap:12px;
      margin-top:10px;
    }
    .field{
      grid-column: span 6;
      display:flex;
      flex-direction:column;
      gap:8px;
    }
    .field.full{ grid-column: span 12; }
    label{
      font-size:12px;
      color:var(--muted2);
      letter-spacing:1px;
      text-transform:uppercase;
    }
    input, select, textarea{
      background: rgba(0,0,0,.45);
      border:1px solid rgba(255,255,255,.12);
      border-radius: 14px;
      padding:12px 12px;
      color:var(--text);
      outline:none;
      font-size:14px;
    }
    textarea{min-height:120px;resize:none;}
    input:focus, select:focus, textarea:focus{
      border-color: rgba(255,255,255,.28);
    }

    .submit-row{
      grid-column: span 12;
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      margin-top:4px;
    }

    /* ===== FOOTER ===== */
    footer{
      padding:70px 18px 90px;
      border-top:1px solid var(--line);
      background: linear-gradient(to top, rgba(0,0,0,.9), rgba(0,0,0,.35));
      max-width:1100px;
      margin:auto;
    }
    .footer-grid{
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:16px;
    }
    .footer-title{
      font-size:40px;
      font-weight:300;
      line-height:1.05;
    }
    .footer-muted{
      margin-top:12px;
      color:var(--muted);
      line-height:1.7;
      font-size:14px;
      max-width:560px;
    }
    .links{
      border:1px solid var(--line);
      border-radius: var(--radius);
      padding:16px;
      background: rgba(255,255,255,.03);
    }
    .links p{
      color:var(--muted);
      font-size:13px;
      margin-bottom:10px;
    }
    .links a{
      display:block;
      color:var(--text);
      text-decoration:none;
      padding:10px 10px;
      border-radius:14px;
      border:1px solid transparent;
      transition:.25s;
      font-size:14px;
    }
    .links a:hover{
      border-color: rgba(255,255,255,.14);
      background: rgba(255,255,255,.06);
      transform: translateY(-2px);
    }

    /* ===== WhatsApp Floating Button ===== */
    .whatsapp{
      position:fixed;
      right:16px;
      bottom:16px;
      z-index:99999;
      width:58px;height:58px;
      border-radius:999px;
      display:flex;
      align-items:center;
      justify-content:center;
      background: rgba(255,255,255,.92);
      color:#000;
      text-decoration:none;
      box-shadow: 0 18px 60px rgba(0,0,0,.6);
      border:1px solid rgba(255,255,255,.9);
      transition:.25s;
    }
    .whatsapp:hover{
      transform: translateY(-3px) scale(1.03);
    }
    .wa-icon{
      width:26px;height:26px;
    }

    /* ===== Reveal Animation Helpers ===== */
    .reveal{
      opacity:0;
      transform: translateY(16px);
      filter: blur(10px);
      transition: all .9s ease;
    }
    .reveal.show{
      opacity:1;
      transform: translateY(0);
      filter: blur(0);
    }

    /* ===== MOBILE ===== */
    @media (max-width: 900px){
      .hero-content{
        grid-template-columns: 1fr;
        gap:18px;
      }
      .hero-actions{
        align-items:flex-start;
      }
      .hero-title{font-size:40px;}
      .card{grid-column: span 12;}
      .media{height:260px;}
      .field{grid-column: span 12;}
      .footer-grid{grid-template-columns: 1fr;}
      nav{gap:6px;}
      nav a{padding:8px 8px;}
    }
  </style>
</head>

<body>

  <!-- NAV -->
  <header>
    <div class="brand"><span class="dot"></span> CATARINK</div>
    <nav>
      <a href="#work">Voitures</a>
      <a href="#booking">Réserver</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <!-- HERO -->
  <section class="hero" id="top">
    <div class="hero-bg" id="heroBg"></div>

    <div class="hero-content">
      <div class="reveal" id="heroText">
        <div class="kicker">Location Auto • Nador</div>
        <h1 class="hero-title">Minimal. Luxe. Rapide.<br/>Votre voiture en 1 minute.</h1>
        <p class="hero-sub">
          CATARINK vous propose des voitures propres, modernes et confortables à Nador.
          Réservation simple + livraison possible.
        </p>
      </div>

      <div class="hero-actions reveal" id="heroBtns">
        <a class="btn primary" href="#booking">🚗 Réserver maintenant</a>
        <a class="btn" href="#work">Voir les voitures</a>
      </div>
    </div>
  </section>

  <!-- WORK -->
  <section id="work">
    <div class="kicker reveal">Selected Cars</div>
    <h2 class="section-title reveal">Nos voitures disponibles</h2>

    <div class="grid">
      <article class="card" data-car="Range Rover Sport">
        <div class="media">
          <span class="badge">LUXE • 2024</span>
          <img src="https://images.unsplash.com/photo-1619767886558-efdc259cde1d?auto=format&fit=crop&w=1800&q=80" alt="Range Rover">
        </div>
        <div class="content">
          <div class="car-name">Range Rover Sport</div>
          <div class="car-meta">Confort premium • Clim • Bluetooth • Automatique</div>
          <div class="card-actions">
            <a class="mini" href="#booking" onclick="selectCar('Range Rover Sport')">Réserver</a>
            <a class="mini" target="_blank" href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20Range%20Rover%20Sport">WhatsApp</a>
          </div>
        </div>
      </article>

      <article class="card" data-car="Mercedes Classe A">
        <div class="media">
          <span class="badge">CONFORT • 2023</span>
          <img src="https://images.unsplash.com/photo-1542362567-b07e54358753?auto=format&fit=crop&w=1800&q=80" alt="Mercedes">
        </div>
        <div class="content">
          <div class="car-name">Mercedes Classe A</div>
          <div class="car-meta">Sport & élégant • Économie • Parfait pour la ville</div>
          <div class="card-actions">
            <a class="mini" href="#booking" onclick="selectCar('Mercedes Classe A')">Réserver</a>
            <a class="mini" target="_blank" href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20Mercedes%20Classe%20A">WhatsApp</a>
          </div>
        </div>
      </article>

      <article class="card" data-car="BMW Série 5">
        <div class="media">
          <span class="badge">BUSINESS • 2024</span>
          <img src="https://images.unsplash.com/photo-1617814076367-b759c7d7e738?auto=format&fit=crop&w=1800&q=80" alt="BMW">
        </div>
        <div class="content">
          <div class="car-name">BMW Série 5</div>
          <div class="car-meta">Puissance & style • Long trajet • Ultra confortable</div>
          <div class="card-actions">
            <a class="mini" href="#booking" onclick="selectCar('BMW Série 5')">Réserver</a>
            <a class="mini" target="_blank" href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20BMW%20S%C3%A9rie%205">WhatsApp</a>
          </div>
        </div>
      </article>

      <article class="card" data-car="Dacia Duster">
        <div class="media">
          <span class="badge">SUV • ÉCO</span>
          <img src="https://images.unsplash.com/photo-1618843479313-40f8d3d7d8b8?auto=format&fit=crop&w=1800&q=80" alt="Duster">
        </div>
        <div class="content">
          <div class="car-name">Dacia Duster</div>
          <div class="car-meta">Pratique • Spacieux • Idéal famille</div>
          <div class="card-actions">
            <a class="mini" href="#booking" onclick="selectCar('Dacia Duster')">Réserver</a>
            <a class="mini" target="_blank" href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20Dacia%20Duster">WhatsApp</a>
          </div>
        </div>
      </article>
    </div>
  </section>

  <!-- BOOKING -->
  <section id="booking">
    <div class="kicker reveal">Booking</div>
    <h2 class="section-title reveal">Réservez votre voiture</h2>

    <div class="panel" id="bookingPanel">
      <p style="color: var(--muted); line-height: 1.7; font-size: 14px;">
        Remplissez le formulaire et cliquez sur <b>Envoyer sur WhatsApp</b>.  
        On vous répond rapidement ✅
      </p>

      <form id="bookingForm">
        <div class="field">
          <label>Nom complet</label>
          <input id="name" type="text" placeholder="Votre nom" required>
        </div>

        <div class="field">
          <label>Téléphone</label>
          <input id="phone" type="tel" placeholder="+212..." required>
        </div>

        <div class="field">
          <label>Voiture</label>
          <select id="car" required>
            <option value="">Choisir une voiture</option>
            <option>Range Rover Sport</option>
            <option>Mercedes Classe A</option>
            <option>BMW Série 5</option>
            <option>Dacia Duster</option>
          </select>
        </div>

        <div class="field">
          <label>Ville</label>
          <select id="city" required>
            <option value="">Choisir</option>
            <option>Nador</option>
            <option>Al Hoceima</option>
            <option>Oujda</option>
            <option>Saïdia</option>
            <option>Autre</option>
          </select>
        </div>

        <div class="field">
          <label>Date début</label>
          <input id="start" type="date" required>
        </div>

        <div class="field">
          <label>Date fin</label>
          <input id="end" type="date" required>
        </div>

        <div class="field full">
          <label>Message</label>
          <textarea id="msg" placeholder="Ex: livraison à l'aéroport / heure / adresse..."></textarea>
        </div>

        <div class="submit-row">
          <button type="submit" class="btn primary" style="cursor:pointer;border:none;">
            📲 Envoyer sur WhatsApp
          </button>
          <a class="btn" href="#work">⬅️ Retour voitures</a>
        </div>
      </form>
    </div>
  </section>

  <!-- FOOTER / CONTACT -->
  <footer id="contact">
    <div class="footer-grid">
      <div class="reveal">
        <div class="kicker">Get in touch</div>
        <div class="footer-title">Let’s create<br/>something extraordinary.</div>
        <p class="footer-muted">
          CATARINK – Location Auto à Nador.  
          خدمة سريعة، ثمن مناسب، و سيارات نقية 👌
        </p>
        <p class="footer-muted" style="margin-top:14px;">
          📍 Nador<br/>
          📞 +212 713 269 054
        </p>
      </div>

      <div class="links reveal">
        <p>Contact rapide</p>
        <a href="tel:+212713269054">📞 Appeler</a>
        <a target="_blank" href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20voiture">💬 WhatsApp</a>
        <a href="#booking">🚗 Réserver</a>
        <a href="#top">⬆️ Haut</a>
      </div>
    </div>
  </footer>

  <!-- WhatsApp Floating -->
  <a class="whatsapp" target="_blank"
     href="https://wa.me/212713269054?text=Salam%20CATARINK%2C%20bghit%20n7جز%20voiture">
    <!-- Simple WhatsApp SVG -->
    <svg class="wa-icon" viewBox="0 0 32 32" fill="none" xmlns="http://www.w3.org/2000/svg">
      <path d="M16.02 3C9.39 3 4 8.3 4 14.82c0 2.28.7 4.4 1.9 6.17L4.6 29l8.2-1.25a12.4 12.4 0 0 0 3.22.42c6.63 0 12.02-5.3 12.02-11.82C28.04 8.3 22.65 3 16.02 3Z" fill="#000"/>
      <path d="M16.02 5.2c5.41 0 9.82 4.3 9.82 9.62 0 5.32-4.41 9.62-9.82 9.62-1.1 0-2.15-.18-3.13-.5l-.7-.23-4.85.74.78-4.56-.46-.7a9.4 9.4 0 0 1-1.46-5.07c0-5.32 4.41-9.62 9.82-9.62Z" fill="#fff"/>
      <path d="M13.9 11.2c-.22-.5-.45-.5-.66-.5h-.56c-.18 0-.48.07-.74.35-.25.28-.97.95-.97 2.31 0 1.36 1 2.68 1.14 2.86.14.18 1.94 3.1 4.8 4.22 2.38.94 2.87.75 3.39.7.52-.05 1.68-.68 1.92-1.34.24-.66.24-1.22.17-1.34-.07-.12-.25-.18-.52-.31-.28-.14-1.68-.83-1.94-.92-.25-.1-.44-.14-.62.14-.18.28-.72.92-.88 1.1-.17.18-.33.21-.61.07-.28-.14-1.2-.44-2.28-1.4-.84-.75-1.4-1.68-1.56-1.96-.16-.28-.02-.43.12-.57.12-.12.28-.31.42-.46.14-.16.18-.28.28-.46.1-.18.05-.35-.02-.5-.07-.14-.61-1.56-.84-2.06Z" fill="#000"/>
    </svg>
  </a>

  <script>
    // ===== Reveal on scroll (blur + fade) =====
    const revealEls = document.querySelectorAll(".reveal, .card, .panel");

    const io = new IntersectionObserver((entries) => {
      entries.forEach((e) => {
        if (e.isIntersecting) e.target.classList.add("show");
      });
    }, { threshold: 0.12 });

    revealEls.forEach(el => io.observe(el));

    // ===== Hero entrance =====
    window.addEventListener("load", () => {
      document.getElementById("heroText").classList.add("show");
      document.getElementById("heroBtns").classList.add("show");
    });

    // ===== Parallax effect =====
    const heroBg = document.getElementById("heroBg");
    window.addEventListener("scroll", () => {
      const y = window.scrollY;
      // move background slightly
      heroBg.style.transform = `translateY(${y * 0.15}px)`;
      // zoom a bit
      heroBg.style.filter = `blur(${Math.min(y/250, 6)}px)`;
    });

    // ===== Select car into form =====
    function selectCar(name){
      const carSelect = document.getElementById("car");
      carSelect.value = name;
    }

    // ===== Booking -> WhatsApp message =====
    document.getElementById("bookingForm").addEventListener("submit", function(e){
      e.preventDefault();

      const name = document.getElementById("name").value.trim();
      const phone = document.getElementById("phone").value.trim();
      const car = document.getElementById("car").value.trim();
      const city = document.getElementById("city").value.trim();
      const start = document.getElementById("start").value;
      const end = document.getElementById("end").value;
      const msg = document.getElementById("msg").value.trim();

      const text =
        `Salam CATARINK%0A` +
        `Bghit n7جز voiture ✅%0A%0A` +
        `👤 Nom: ${encodeURIComponent(name)}%0A` +
        `📞 Tel: ${encodeURIComponent(phone)}%0A` +
        `🚗 Voiture: ${encodeURIComponent(car)}%0A` +
        `📍 Ville: ${encodeURIComponent(city)}%0A` +
        `📅 Début: ${encodeURIComponent(start)}%0A` +
        `📅 Fin: ${encodeURIComponent(end)}%0A%0A` +
        `📝 Message: ${encodeURIComponent(msg || "—")}`;

      const wa = `https://wa.me/212713269054?text=${text}`;
      window.open(wa, "_blank");
    });
  </script>

</body>
</html>
