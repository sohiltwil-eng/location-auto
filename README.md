<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CATARINK | كراء السيارات - NADOR</title>

  <style>
    :root{
      --bg:#0b0f19;
      --card:#121a2a;
      --card2:#0f1626;
      --text:#ffffff;
      --muted:#b7c0d6;
      --brand:#25D366;
      --brand2:#2b7cff;
      --line:rgba(255,255,255,.08);
      --shadow: 0 18px 40px rgba(0,0,0,.35);
      --radius:22px;
    }

    *{box-sizing:border-box}
    body{
      margin:0;
      font-family: Arial, Helvetica, sans-serif;
      background: radial-gradient(900px 500px at 80% -10%, rgba(43,124,255,.25), transparent 55%),
                  radial-gradient(900px 500px at 10% 0%, rgba(37,211,102,.18), transparent 55%),
                  var(--bg);
      color:var(--text);
    }

    a{color:inherit;text-decoration:none}
    img{max-width:100%;display:block}

    .container{
      max-width:1100px;
      margin:0 auto;
      padding:18px;
    }

    /* Header */
    header{
      position:sticky;
      top:0;
      z-index:50;
      background: rgba(11,15,25,.72);
      backdrop-filter: blur(10px);
      border-bottom:1px solid var(--line);
    }

    .nav{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      padding:14px 0;
    }

    .logo{
      display:flex;
      align-items:center;
      gap:10px;
      font-weight:bold;
      letter-spacing:.5px;
    }

    .logo-badge{
      font-size:12px;
      color:var(--muted);
      border:1px solid var(--line);
      padding:6px 10px;
      border-radius:999px;
    }

    .nav-links{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      justify-content:flex-end;
    }

    .nav-links a{
      padding:9px 12px;
      border-radius:999px;
      border:1px solid var(--line);
      color:var(--muted);
      transition:.2s;
    }
    .nav-links a:hover{
      color:#fff;
      border-color:rgba(255,255,255,.18);
      transform:translateY(-2px);
    }

    /* Hero (جوج مربعات بحال الرسم) */
    .hero{
      margin-top:16px;
      display:grid;
      grid-template-columns: 1.2fr .8fr;
      gap:14px;
    }

    .hero-box{
      background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      border:1px solid var(--line);
      border-radius:var(--radius);
      box-shadow:var(--shadow);
      padding:18px;
      min-height:180px;
      overflow:hidden;
      position:relative;
    }

    .hero-box::after{
      content:"";
      position:absolute;
      inset:-60px;
      background: radial-gradient(circle, rgba(37,211,102,.18), transparent 60%);
      opacity:.6;
      transform: rotate(15deg);
      pointer-events:none;
    }

    .hero h1{
      margin:0 0 10px;
      font-size:28px;
      position:relative;
      z-index:2;
    }

    .hero p{
      margin:0;
      color:var(--muted);
      line-height:1.8;
      position:relative;
      z-index:2;
    }

    .cta{
      margin-top:14px;
      display:flex;
      gap:10px;
      flex-wrap:wrap;
      position:relative;
      z-index:2;
    }

    .btn{
      padding:12px 16px;
      border-radius:14px;
      border:1px solid var(--line);
      background:transparent;
      color:#fff;
      cursor:pointer;
      transition:.2s;
      font-weight:bold;
    }

    .btn.main{
      background:var(--brand);
      border-color:transparent;
      color:#001b0b;
    }

    .btn.blue{
      background: rgba(43,124,255,.15);
      border-color: rgba(43,124,255,.35);
    }

    /* Sections */
    section{margin-top:18px}
    .section-title{
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:10px;
      margin-bottom:10px;
    }
    .section-title h2{
      margin:0;
      font-size:18px;
    }
    .section-title span{
      color:var(--muted);
      font-size:13px;
    }

    /* About us */
    .about{
      background:var(--card);
      border:1px solid var(--line);
      border-radius:var(--radius);
      padding:18px;
      box-shadow:var(--shadow);
    }
    .about p{margin:0;color:var(--muted);line-height:1.9}

    /* 3 Buttons (3 مربعات صغار) */
    .quick{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:12px;
      margin-top:14px;
    }

    .quick .q{
      background:var(--card2);
      border:1px solid var(--line);
      border-radius:18px;
      padding:14px;
      min-height:90px;
      transition:.25s ease;
      box-shadow: 0 10px 30px rgba(0,0,0,.2);
    }
    .quick .q:hover{
      transform: translateY(-6px);
      border-color: rgba(255,255,255,.16);
    }

    .q h3{margin:0 0 8px;font-size:15px}
    .q p{margin:0;color:var(--muted);font-size:13px;line-height:1.6}

    /* Products grid */
    .products{
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap:12px;
    }

    .product{
      background: linear-gradient(180deg, rgba(255,255,255,.06), rgba(255,255,255,.03));
      border:1px solid var(--line);
      border-radius:18px;
      overflow:hidden;
      box-shadow:var(--shadow);
      transition:.25s ease;
    }

    .product:hover{
      transform: translateY(-6px) scale(1.01);
      border-color: rgba(37,211,102,.35);
    }

    .product img{
      height:140px;
      width:100%;
      object-fit:cover;
      background:#0a0f1a;
    }

    .product .info{
      padding:12px;
    }

    .product .info h4{
      margin:0 0 6px;
      font-size:15px;
    }

    .product .info p{
      margin:0 0 10px;
      color:var(--muted);
      font-size:13px;
      line-height:1.6;
    }

    .product .meta{
      display:flex;
      gap:8px;
      flex-wrap:wrap;
    }

    .tag{
      font-size:12px;
      padding:6px 10px;
      border-radius:999px;
      border:1px solid var(--line);
      color:var(--muted);
      background: rgba(255,255,255,.03);
    }

    .book{
      margin-top:10px;
      display:flex;
      gap:8px;
      flex-wrap:wrap;
    }

    .book a{
      display:inline-block;
      padding:10px 12px;
      border-radius:14px;
      border:1px solid var(--line);
      font-weight:bold;
      font-size:13px;
      transition:.2s;
    }

    .book a:hover{transform:translateY(-2px)}

    .book a.whatsapp{
      background:var(--brand);
      border-color:transparent;
      color:#001b0b;
    }

    .book a.call{
      background: rgba(255,255,255,.05);
      color:#fff;
    }

    /* Blog */
    .blog{
      background:var(--card);
      border:1px solid var(--line);
      border-radius:var(--radius);
      padding:18px;
      box-shadow:var(--shadow);
    }

    .blog-grid{
      display:grid;
      grid-template-columns: repeat(3, 1fr);
      gap:12px;
      margin-top:10px;
    }

    .blog-card{
      background: rgba(255,255,255,.04);
      border:1px solid var(--line);
      border-radius:18px;
      padding:14px;
      transition:.25s ease;
    }

    .blog-card:hover{
      transform: translateY(-6px);
      border-color: rgba(43,124,255,.35);
    }

    .blog-card h4{margin:0 0 8px}
    .blog-card p{margin:0;color:var(--muted);font-size:13px;line-height:1.7}

    /* Newsletter */
    .newsletter{
      background: linear-gradient(90deg, rgba(37,211,102,.12), rgba(43,124,255,.12));
      border:1px solid var(--line);
      border-radius:var(--radius);
      padding:18px;
      box-shadow:var(--shadow);
      display:flex;
      align-items:center;
      justify-content:space-between;
      gap:12px;
      flex-wrap:wrap;
    }

    .newsletter .left{
      max-width:520px;
    }

    .newsletter h3{margin:0 0 6px}
    .newsletter p{margin:0;color:var(--muted);line-height:1.7}

    .newsletter form{
      display:flex;
      gap:10px;
      flex-wrap:wrap;
    }

    input{
      padding:12px 14px;
      border-radius:14px;
      border:1px solid var(--line);
      background: rgba(0,0,0,.25);
      color:#fff;
      outline:none;
      min-width:220px;
    }

    /* Text bar */
    .textbar{
      background:var(--card2);
      border:1px solid var(--line);
      border-radius:var(--radius);
      padding:18px;
      box-shadow:var(--shadow);
      color:var(--muted);
      line-height:1.9;
    }

    /* Footer */
    footer{
      margin-top:18px;
      padding:18px;
      border-top:1px solid var(--line);
      color:var(--muted);
      text-align:center;
    }

    /* Floating WhatsApp */
    .float-wa{
      position:fixed;
      left:16px;
      bottom:16px;
      background:var(--brand);
      color:#001b0b;
      padding:12px 14px;
      border-radius:999px;
      font-weight:bold;
      box-shadow: 0 18px 35px rgba(0,0,0,.35);
      border:1px solid rgba(255,255,255,.12);
      transition:.2s;
      z-index:99;
    }
    .float-wa:hover{
      transform: translateY(-3px);
    }

    /* ===== Animations ===== */
    @keyframes fadeUp{
      from{opacity:0; transform: translateY(18px)}
      to{opacity:1; transform: translateY(0)}
    }
    @keyframes fadeLeft{
      from{opacity:0; transform: translateX(-18px)}
      to{opacity:1; transform: translateX(0)}
    }
    @keyframes glow{
      0%{box-shadow: 0 0 0 rgba(37,211,102,0)}
      100%{box-shadow: 0 0 30px rgba(37,211,102,.25)}
    }

    .anim{
      opacity:0;
      transform: translateY(18px);
    }

    .show{
      opacity:1;
      transform: translateY(0);
      animation: fadeUp .8s ease forwards;
    }

    .hero-anim{
      animation: fadeLeft .9s ease forwards;
    }

    .btn:hover{
      transform: translateY(-3px);
      transition:.2s;
    }

    .btn.main:hover{
      animation: glow .6s ease;
    }

    /* Responsive */
    @media(max-width: 980px){
      .hero{grid-template-columns:1fr}
      .products{grid-template-columns: repeat(2, 1fr);}
      .blog-grid{grid-template-columns:1fr}
      .quick{grid-template-columns:1fr}
    }
  </style>
</head>

<body>

<header>
  <div class="container">
    <div class="nav">
      <div class="logo">
        <span>🚗 CATARINK</span>
        <span class="logo-badge">NADOR</span>
      </div>

      <div class="nav-links">
        <a href="#about">حولنا</a>
        <a href="#cars">السيارات</a>
        <a href="#blog">نصائح</a>
        <a href="#contact">تواصل</a>
      </div>
    </div>
  </div>
</header>

<main class="container">

  <!-- Hero -->
  <div class="hero">
    <div class="hero-box anim hero-anim">
      <h1>كراء السيارات في الناظور 🚘</h1>
      <p>
        مرحبا بك في <b>CATARINK</b> 🌟  
        نوفر لك سيارات نظيفة، ثمن مناسب، وخدمة سريعة عبر واتساب.
      </p>

      <div class="cta">
        <button class="btn main" onclick="goWhatsApp()">📲 حجز عبر واتساب</button>
        <button class="btn blue" onclick="document.getElementById('cars').scrollIntoView({behavior:'smooth'})">🚗 شوف السيارات</button>
      </div>
    </div>

    <div class="hero-box anim">
      <h1>📍 NADOR</h1>
      <p>
        خدمة كراء سيارات يومية / أسبوعية / شهرية.  
        متوفرين 24/24 وكنجاوبوك بسرعة.
      </p>
      <div class="cta">
        <a class="btn" href="tel:+212713269054">📞 اتصال</a>
        <a class="btn" href="https://maps.google.com/?q=Nador" target="_blank">🗺️ Google Maps</a>
      </div>
    </div>
  </div>

  <!-- About -->
  <section class="about anim" id="about">
    <div class="section-title">
      <h2>ℹ️ About us</h2>
      <span>CATARINK | كراء السيارات</span>
    </div>

    <p>
      نحن شركة كراء سيارات في <b>الناظور</b>، كنوفرو سيارات مريحة و اقتصادية للعائلات والسفر.
      الهدف ديالنا هو نخليو التجربة ديالك سهلة: كتختار السيارة ➜ كتواصل معنا ➜ كتحجز بسرعة.
    </p>

    <!-- 3 buttons -->
    <div class="quick">
      <div class="q anim">
        <h3>⚡ خدمة سريعة</h3>
        <p>كتجاوبك بسرعة عبر واتساب وكنسيفطو ليك التفاصيل.</p>
      </div>

      <div class="q anim">
        <h3>💰 أثمنة مناسبة</h3>
        <p>ثمن مزيان حسب الأيام والسيارة، ومرونة فالحجز.</p>
      </div>

      <div class="q anim">
        <h3>🛡️ ثقة و نظافة</h3>
        <p>سيارات نقية ومهيأة للسفر والمدينة.</p>
      </div>
    </div>
  </section>

  <!-- Products -->
  <section id="cars">
    <div class="section-title">
      <h2>🚗 Products (السيارات)</h2>
      <span>اختار السيارة اللي كتناسـبك</span>
    </div>

    <div class="products">
      <!-- Duster -->
      <div class="product anim">
        <img src="https://images.unsplash.com/photo-1542362567-b07e54358753?q=80&w=1200&auto=format&fit=crop" alt="Dacia Duster">
        <div class="info">
          <h4>🚙 Dacia Duster</h4>
          <p> SUV robuste et surélevé, idéal pour la famille et les voyages. </p>
          <div class="meta">
            <span class="tag">SUV</span>
            <span class="tag">Voyage</span>
            <span class="tag">Famille</span>
          </div>

          <div class="book">
            <a class="whatsapp" href="https://wa.me/212713269054?text=سلام%20بغيت%20نحجز%20Dacia%20Duster%20في%20الناظور" target="_blank">واتساب</a>
            <a class="call" href="tel:+212713269054">اتصال</a>
          </div>
        </div>
      </div>

      <!-- Logan -->
      <div class="product anim">
        <img src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1200&auto=format&fit=crop" alt="Dacia Logan">
        <div class="info">
          <h4>🚘 Dacia Logan</h4>
          <p> Berline pratique et spacieuse, adaptée à un usage familial. </p>
          <div class="meta">
            <span class="tag">Berline</span>
            <span class="tag">Spacieuse</span>
            <span class="tag">Économique</span>
          </div>

          <div class="book">
            <a class="whatsapp" href="https://wa.me/212713269054?text=سلام%20بغيت%20نحجز%20Dacia%20Logan%20في%20الناظور" target="_blank">واتساب</a>
            <a class="call" href="tel:+212713269054">اتصال</a>
          </div>
        </div>
      </div>

      <!-- Clio -->
      <div class="product anim">
        <img src="https://images.unsplash.com/photo-1549924231-f129b911e442?q=80&w=1200&auto=format&fit=crop" alt="Renault Clio">
        <div class="info">
          <h4>🚗 Renault Clio</h4>
          <p> Citadine compacte et élégante, parfaite pour la ville et économique. </p>
          <div class="meta">
            <span class="tag">Citadine</span>
            <span class="tag">Ville</span>
            <span class="tag">Compacte</span>
          </div>

          <div class="book">
            <a class="whatsapp" href="https://wa.me/212713269054?text=سلام%20بغيت%20نحجز%20Renault%20Clio%20في%20الناظور" target="_blank">واتساب</a>
            <a class="call" href="tel:+212713269054">اتصال</a>
          </div>
        </div>
      </div>

      <!-- Extra car -->
      <div class="product anim">
        <img src="https://images.unsplash.com/photo-1502877338535-766e1452684a?q=80&w=1200&auto=format&fit=crop" alt="Car">
        <div class="info">
          <h4>⭐ سيارة أخرى</h4>
          <p>إذا بغيتي موديل آخر، صيفط لينا فواتساب ونعطيوك المتوفر.</p>
          <div class="meta">
            <span class="tag">Disponible</span>
            <span class="tag">WhatsApp</span>
          </div>

          <div class="book">
            <a class="whatsapp" href="https://wa.me/212713269054?text=سلام%20بغيت%20نعرف%20شنو%20السيارات%20المتوفرة%20عندكم" target="_blank">واتساب</a>
            <a class="call" href="tel:+212713269054">اتصال</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Blog -->
  <section class="blog anim" id="blog">
    <div class="section-title">
      <h2>📝 Blog (نصائح)</h2>
      <span>نصائح قبل كراء السيارة</span>
    </div>

    <div class="blog-grid">
      <div class="blog-card anim">
        <h4>✅ شنو خاصك قبل الحجز؟</h4>
        <p>حدد الأيام، المدينة، ونوع السيارة، وعيط لينا ولا صيفط فواتساب.</p>
      </div>

      <div class="blog-card anim">
        <h4>🛡️ السلامة فالسفر</h4>
        <p>ديما راقب الزيت والهواء، وخلي الوثائق معاك باش تكون مرتاح.</p>
      </div>

      <div class="blog-card anim">
        <h4>💡 كيفاش تختار السيارة؟</h4>
        <p>المدينة = Clio، السفر والعائلة = Duster، استعمال عائلي = Logan.</p>
      </div>
    </div>
  </section>

  <!-- Newsletter -->
  <section class="newsletter anim">
    <div class="left">
      <h3>📩 Newsletter</h3>
      <p>خلي الإيميل ديالك باش توصلك العروض والتخفيضات ديال CATARINK.</p>
    </div>

    <form onsubmit="event.preventDefault(); alert('شكرا! توصلنا بالإيميل ديالك ✅');">
      <input type="email" placeholder="كتب الإيميل ديالك..." required />
      <button class="btn main" type="submit">إرسال</button>
    </form>
  </section>

  <!-- Text bar -->
  <section class="textbar anim" id="contact">
    <b>📞 Contact:</b><br>
    CATARINK - NADOR <br>
    الهاتف: <a href="tel:+212713269054" style="color:#fff;font-weight:bold;">+212 713269054</a><br>
    الموقع: <a href="https://catarink.ma" target="_blank" style="color:#fff;font-weight:bold;">catarink.ma</a>
  </section>

</main>

<footer>
  © <span id="year"></span> CATARINK - NADOR | جميع الحقوق محفوظة
</footer>

<a class="float-wa" href="https://wa.me/212713269054?text=سلام%20بغيت%20نحجز%20سيارة%20من%20CATARINK%20في%20الناظور" target="_blank">
  💬 WhatsApp
</a>

<script>
  // سنة تلقائية
  document.getElementById("year").textContent = new Date().getFullYear();

  // زر واتساب
  function goWhatsApp(){
    window.open("https://wa.me/212713269054?text=سلام%20بغيت%20نحجز%20سيارة%20من%20CATARINK%20في%20الناظور", "_blank");
  }

  // Animation on scroll
  const items = document.querySelectorAll(".anim");
  const observer = new IntersectionObserver((entries)=>{
    entries.forEach((entry)=>{
      if(entry.isIntersecting){
        entry.target.classList.add("show");
      }
    });
  }, {threshold: 0.15});

  items.forEach(el => observer.observe(el));
</script>

</body>
</html>
