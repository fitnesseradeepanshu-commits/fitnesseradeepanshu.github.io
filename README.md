# fitnesseradeepanshu.github.io
MY Portfolio Website 
<!DOCTYPE html>  <html lang="en">  
<head>  
<meta charset="UTF-8"/>  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>Deepanshu — Web Developer</title>  
<link rel="preconnect" href="https://fonts.googleapis.com">  
<link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&family=Syne:wght@700;800&display=swap" rel="stylesheet">  
<style>  
:root{  
  --bg:#0a0a0f;  
  --surface:#111118;  
  --card:#16161f;  
  --border:rgba(255,255,255,.08);  
  --border2:rgba(255,255,255,.13);  
  --violet:#7c3aed;  
  --violet-light:#a78bfa;  
  --rose:#f43f5e;  
  --rose-light:#fb7185;  
  --amber:#f59e0b;  
  --amber-light:#fcd34d;  
  --cyan:#06b6d4;  
  --cyan-light:#67e8f9;  
  --emerald:#10b981;  
  --g1:linear-gradient(135deg,#7c3aed,#f43f5e);  
  --g2:linear-gradient(135deg,#f59e0b,#f43f5e);  
  --g3:linear-gradient(135deg,#06b6d4,#7c3aed);  
  --g4:linear-gradient(135deg,#10b981,#06b6d4);  
  --g-hero:linear-gradient(135deg,#7c3aed 0%,#f43f5e 50%,#f59e0b 100%);  
  --text:#f0f0ff;  
  --muted:#8b8ba7;  
  --muted2:#b0b0cc;  
  --font:'Plus Jakarta Sans',sans-serif;  
  --font-head:'Syne',sans-serif;  
}  
*,::before,::after{box-sizing:border-box;margin:0;padding:0}  
html{scroll-behavior:smooth}  
body{background:var(--bg);color:var(--text);font-family:var(--font);font-weight:400;line-height:1.65;overflow-x:hidden}  
img{display:block;max-width:100%}  
a{color:inherit;text-decoration:none}  
ul{list-style:none}  .mesh{
position:fixed;inset:0;pointer-events:none;z-index:0;
background:
radial-gradient(ellipse 700px 500px at 10% 10%,rgba(124,58,237,.13) 0%,transparent 70%),
radial-gradient(ellipse 500px 400px at 90% 80%,rgba(244,63,94,.10) 0%,transparent 70%),
radial-gradient(ellipse 400px 400px at 50% 50%,rgba(245,158,11,.05) 0%,transparent 70%);
}

/* NAV */
nav{
position:fixed;top:0;left:0;right:0;z-index:200;
padding:16px 56px;
display:flex;align-items:center;justify-content:space-between;
background:rgba(10,10,15,.8);
backdrop-filter:blur(24px);
border-bottom:1px solid var(--border);
}
.nav-logo{font-family:var(--font-head);font-size:22px;font-weight:800;background:var(--g1);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.nav-links{display:flex;gap:34px}
.nav-links a{font-size:13px;font-weight:600;color:var(--muted2);transition:.2s}
.nav-links a:hover{color:#fff}
.nav-cta{padding:10px 24px;border-radius:999px;background:var(--g1);font-size:13px;font-weight:700;color:#fff;box-shadow:0 4px 20px rgba(124,58,237,.4);transition:.25s}
.nav-cta:hover{transform:translateY(-2px);box-shadow:0 8px 30px rgba(124,58,237,.55)}

/* HERO */
header{
min-height:100vh;display:grid;grid-template-columns:1.1fr .9fr;
align-items:center;padding:140px 80px 80px;gap:60px;position:relative;z-index:1;
}
.hero-chip{
display:inline-flex;align-items:center;gap:8px;
padding:8px 16px;border-radius:999px;
background:rgba(124,58,237,.15);border:1px solid rgba(124,58,237,.35);
font-size:12px;font-weight:600;color:var(--violet-light);margin-bottom:24px;
}
.hero-chip .dot{width:7px;height:7px;border-radius:50%;background:#10b981;box-shadow:0 0 8px #10b981;animation:blink 1.6s infinite}
@keyframes blink{50%{opacity:.3}}
.hero-title{font-family:var(--font-head);font-size:clamp(52px,7vw,96px);font-weight:800;line-height:.95;letter-spacing:-2px;margin-bottom:24px}
.hero-title .grad{background:var(--g-hero);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hero-sub{font-size:17px;font-weight:400;color:var(--muted2);max-width:460px;line-height:1.8;margin-bottom:36px}
.hero-btns{display:flex;gap:14px;flex-wrap:wrap;margin-bottom:40px}
.btn{display:inline-flex;align-items:center;gap:8px;padding:14px 30px;border-radius:999px;font-weight:700;font-size:14px;transition:.25s;cursor:pointer;font-family:var(--font)}
.btn-grad{background:var(--g1);color:#fff;box-shadow:0 6px 24px rgba(124,58,237,.4);border:none}
.btn-grad:hover{transform:translateY(-3px);box-shadow:0 12px 36px rgba(124,58,237,.55)}
.btn-outline{border:1.5px solid var(--border2);color:var(--muted2);background:rgba(255,255,255,.04)}
.btn-outline:hover{border-color:rgba(255,255,255,.3);color:#fff}
.hero-stack{display:flex;flex-wrap:wrap;gap:10px}
.stack-pill{padding:7px 16px;border-radius:999px;font-size:12px;font-weight:600;border:1px solid var(--border2);color:var(--muted2);background:rgba(255,255,255,.04);transition:.2s}
.stack-pill:hover{color:#fff;border-color:rgba(255,255,255,.3)}

/* HERO PHOTO */
.hero-visual{position:relative;display:flex;justify-content:center;align-items:center}
.photo-wrap{position:relative;width:340px}
.photo-ring{position:relative;padding:3px;border-radius:28px;background:var(--g-hero);box-shadow:0 0 80px rgba(124,58,237,.3),0 0 40px rgba(244,63,94,.2)}
.photo-ring img{width:100%;height:420px;object-fit:cover;object-position:top center;border-radius:26px;display:block}
.fcard{position:absolute;background:rgba(22,22,31,.9);border:1px solid var(--border2);border-radius:16px;padding:14px 18px;backdrop-filter:blur(20px);box-shadow:0 16px 48px rgba(0,0,0,.5);white-space:nowrap}
.fcard-avail{top:-16px;right:-24px;display:flex;align-items:center;gap:8px;font-size:12px;font-weight:600;color:var(--emerald)}
.fcard-avail .dot2{width:8px;height:8px;border-radius:50%;background:var(--emerald);box-shadow:0 0 8px var(--emerald);animation:blink 1.4s infinite}
.fcard-stat{bottom:-16px;left:-24px;text-align:center}
.fcard-stat .big{font-family:var(--font-head);font-size:32px;font-weight:800;background:var(--g1);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.fcard-stat .tiny{font-size:11px;color:var(--muted);margin-top:2px}
.fcard-exp{bottom:90px;right:-30px}
.fcard-exp .big2{font-family:var(--font-head);font-size:26px;font-weight:800;background:var(--g2);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.fcard-exp .tiny{font-size:11px;color:var(--muted)}

/* SECTIONS */
.sec{padding:100px 80px;position:relative;z-index:1}
.sec-inner{max-width:1100px;margin:0 auto}
.sec-label{display:inline-flex;align-items:center;gap:8px;font-size:12px;font-weight:700;letter-spacing:2px;text-transform:uppercase;margin-bottom:14px}
.sec-label .bar{width:24px;height:2px;border-radius:2px}
.sec-title{font-family:var(--font-head);font-size:clamp(36px,4.5vw,58px);font-weight:800;letter-spacing:-1px;line-height:1.05;margin-bottom:56px}
.g1t{background:var(--g1);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.g2t{background:var(--g2);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.g3t{background:var(--g3);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.g4t{background:var(--g4);-webkit-background-clip:text;-webkit-text-fill-color:transparent}

/* SERVICES */
#services{background:var(--surface)}
.services-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.svc{background:var(--card);border:1px solid var(--border);border-radius:22px;padding:32px;transition:.3s;position:relative}
.svc:hover{transform:translateY(-6px)}
.svc-1:hover{border-color:rgba(124,58,237,.4);box-shadow:0 20px 60px rgba(124,58,237,.15)}
.svc-2:hover{border-color:rgba(244,63,94,.4);box-shadow:0 20px 60px rgba(244,63,94,.15)}
.svc-3:hover{border-color:rgba(245,158,11,.4);box-shadow:0 20px 60px rgba(245,158,11,.15)}
.svc-4:hover{border-color:rgba(6,182,212,.4);box-shadow:0 20px 60px rgba(6,182,212,.15)}
.svc-5:hover{border-color:rgba(16,185,129,.4);box-shadow:0 20px 60px rgba(16,185,129,.15)}
.svc-6:hover{border-color:rgba(167,139,250,.4);box-shadow:0 20px 60px rgba(167,139,250,.15)}
.svc-icon{width:56px;height:56px;border-radius:14px;display:flex;align-items:center;justify-content:center;font-size:26px;margin-bottom:20px}
.svc h3{font-family:var(--font-head);font-size:20px;font-weight:800;margin-bottom:10px}
.svc p{color:var(--muted);font-size:14px;line-height:1.75}

/* ABOUT */
#about{display:grid;grid-template-columns:1fr 1fr;gap:80px;align-items:center;padding:100px 80px;position:relative;z-index:1}
.about-left h2{font-family:var(--font-head);font-size:clamp(34px,4vw,52px);font-weight:800;letter-spacing:-1px;line-height:1.1;margin-bottom:20px}
.about-left p{color:var(--muted2);font-size:15px;line-height:1.9;margin-bottom:14px}
.chips{display:flex;flex-wrap:wrap;gap:10px;margin-top:24px}
.chip{padding:8px 16px;border-radius:999px;font-size:12px;font-weight:700}
.chip-v{background:rgba(124,58,237,.15);border:1px solid rgba(124,58,237,.3);color:var(--violet-light)}
.chip-r{background:rgba(244,63,94,.12);border:1px solid rgba(244,63,94,.28);color:var(--rose-light)}
.chip-a{background:rgba(245,158,11,.12);border:1px solid rgba(245,158,11,.28);color:var(--amber-light)}
.chip-c{background:rgba(6,182,212,.12);border:1px solid rgba(6,182,212,.28);color:var(--cyan-light)}
.stats-grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.stat-card{border-radius:22px;padding:30px;text-align:center}
.stat-card-1{background:linear-gradient(135deg,rgba(124,58,237,.18),rgba(167,139,250,.06));border:1px solid rgba(124,58,237,.25)}
.stat-card-2{background:linear-gradient(135deg,rgba(244,63,94,.15),rgba(251,113,133,.05));border:1px solid rgba(244,63,94,.22)}
.stat-card-3{background:linear-gradient(135deg,rgba(245,158,11,.15),rgba(252,211,77,.05));border:1px solid rgba(245,158,11,.22)}
.stat-card-4{background:linear-gradient(135deg,rgba(16,185,129,.15),rgba(52,211,153,.05));border:1px solid rgba(16,185,129,.22)}
.stat-num{font-family:var(--font-head);font-size:54px;font-weight:800;line-height:1}
.stat-label{font-size:13px;font-weight:500;color:var(--muted2);margin-top:6px}

/* PROJECTS */
#projects{background:var(--surface)}
.projects-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.proj{background:var(--card);border:1px solid var(--border);border-radius:22px;overflow:hidden;transition:.35s}
.proj:hover{transform:translateY(-8px);box-shadow:0 32px 80px rgba(0,0,0,.6)}
.proj:hover .proj-img{transform:scale(1.07)}
.proj-img-wrap{overflow:hidden;height:190px}
.proj-img{width:100%;height:100%;object-fit:cover;transition:.5s}
.proj-body{padding:24px}
.proj-tag{display:inline-block;padding:4px 12px;border-radius:999px;font-size:11px;font-weight:700;margin-bottom:10px}
.pt1{background:rgba(124,58,237,.2);color:var(--violet-light)}
.pt2{background:rgba(244,63,94,.18);color:var(--rose-light)}
.pt3{background:rgba(245,158,11,.18);color:var(--amber-light)}
.proj h3{font-family:var(--font-head);font-size:20px;font-weight:800;margin-bottom:8px}
.proj p{color:var(--muted);font-size:13px;line-height:1.7;margin-bottom:16px}
.proj-link{display:inline-flex;align-items:center;gap:6px;font-size:13px;font-weight:700;transition:.2s}
.proj-link:hover{gap:10px}

/* PRICING */
#pricing{padding:100px 80px;position:relative;z-index:1}
.pricing-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px;max-width:940px;margin:0 auto}
.plan{background:var(--card);border:1px solid var(--border);border-radius:22px;padding:38px;position:relative;overflow:hidden;transition:.3s}
.plan:hover{transform:translateY(-6px)}
.plan.hot{border:1.5px solid rgba(124,58,237,.5);background:linear-gradient(160deg,rgba(124,58,237,.1) 0%,var(--card) 60%);box-shadow:0 0 60px rgba(124,58,237,.14)}
.plan-badge{position:absolute;top:22px;right:22px;padding:4px 12px;border-radius:999px;font-size:10px;font-weight:800;letter-spacing:1px;background:var(--g1);color:#fff}
.plan-name{font-size:13px;font-weight:700;letter-spacing:1px;text-transform:uppercase;color:var(--muted);margin-bottom:16px}
.plan-price{font-family:var(--font-head);font-size:58px;font-weight:800;line-height:1;margin-bottom:6px}
.plan-curr{font-size:28px;vertical-align:top;margin-top:10px;display:inline-block}
.plan-sub{font-size:13px;color:var(--muted);margin-bottom:28px}
.plan-list{margin-bottom:32px}
.plan-list li{padding:11px 0;border-bottom:1px solid var(--border);font-size:14px;color:var(--muted2);display:flex;align-items:center;gap:10px}
.plan-list li:last-child{border:none}
.plan-list li::before{width:18px;height:18px;border-radius:50%;flex-shrink:0;display:inline-flex;align-items:center;justify-content:center;font-size:10px;font-weight:800;content:"✓";text-align:center;line-height:18px}
.p1 li::before{background:rgba(245,158,11,.2);color:var(--amber)}
.p2 li::before{background:rgba(124,58,237,.2);color:var(--violet-light)}
.p3 li::before{background:rgba(244,63,94,.2);color:var(--rose-light)}

/* TESTIMONIALS */
#testimonials{background:var(--surface)}
.testi-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:22px}
.testi{border-radius:22px;padding:30px;border:1px solid var(--border);transition:.3s}
.t1{background:linear-gradient(160deg,rgba(124,58,237,.1),var(--card))}
.t2{background:linear-gradient(160deg,rgba(244,63,94,.08),var(--card))}
.t3{background:linear-gradient(160deg,rgba(245,158,11,.08),var(--card))}
.testi:hover{transform:translateY(-5px)}
.testi-stars{color:var(--amber);font-size:14px;letter-spacing:2px;margin-bottom:14px}
.testi-body{font-size:14px;color:var(--muted2);line-height:1.8;margin-bottom:20px;font-style:italic}
.testi-name{font-size:13px;font-weight:700}
.testi-role{font-size:11px;color:var(--muted);margin-top:2px}

/* CONTACT */
#contact{padding:100px 80px;position:relative;z-index:1}
.contact-wrap{display:grid;grid-template-columns:1fr 1fr;gap:50px;max-width:1000px;margin:0 auto}
.contact-form-box,.contact-info-box{background:var(--card);border:1px solid var(--border);border-radius:22px;padding:42px}
.contact-form-box h3{font-family:var(--font-head);font-size:28px;font-weight:800;margin-bottom:6px}
.contact-form-box>p{color:var(--muted);font-size:13px;margin-bottom:28px}
.flabel{display:block;font-size:11px;font-weight:700;letter-spacing:1.5px;text-transform:uppercase;margin-bottom:8px;color:var(--muted2)}
.finput,.ftextarea{width:100%;background:rgba(255,255,255,.04);border:1.5px solid var(--border);border-radius:12px;padding:13px 18px;color:var(--text);font-family:var(--font);font-size:14px;transition:.2s;outline:none;resize:none;margin-bottom:18px}
.finput:focus,.ftextarea:focus{border-color:var(--violet);background:rgba(124,58,237,.07)}
.ftextarea{height:120px}
.contact-info-box h3{font-family:var(--font-head);font-size:28px;font-weight:800;margin-bottom:10px}
.contact-info-box>p{color:var(--muted2);font-size:14px;line-height:1.8;margin-bottom:30px}
.cinfo{display:flex;align-items:center;gap:16px;padding:14px 0;border-bottom:1px solid var(--border)}
.cinfo:last-of-type{border:none}
.cinfo-icon{width:44px;height:44px;border-radius:12px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:20px}
.ci1{background:linear-gradient(135deg,rgba(16,185,129,.2),rgba(6,182,212,.1));border:1px solid rgba(16,185,129,.2)}
.ci2{background:linear-gradient(135deg,rgba(124,58,237,.2),rgba(167,139,250,.1));border:1px solid rgba(124,58,237,.2)}
.ci3{background:linear-gradient(135deg,rgba(245,158,11,.2),rgba(252,211,77,.1));border:1px solid rgba(245,158,11,.2)}
.cinfo-label{font-size:11px;color:var(--muted);margin-bottom:2px}
.cinfo-val{font-size:14px;font-weight:600}
.wa-big{display:flex;align-items:center;justify-content:center;gap:10px;margin-top:28px;width:100%;padding:15px;border-radius:999px;background:linear-gradient(135deg,#25d366,#075e54);font-weight:800;font-size:15px;color:#fff;box-shadow:0 8px 28px rgba(37,211,102,.35);transition:.25s;font-family:var(--font)}
.wa-big:hover{transform:translateY(-3px);box-shadow:0 14px 40px rgba(37,211,102,.5)}

/* FOOTER */
footer{padding:34px 80px;border-top:1px solid var(--border);display:flex;justify-content:space-between;align-items:center;position:relative;z-index:1}
.footer-logo{font-family:var(--font-head);font-size:20px;font-weight:800;background:var(--g1);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.footer-links{display:flex;gap:22px}
.footer-links a{font-size:13px;color:var(--muted);font-weight:500;transition:.2s}
.footer-links a:hover{color:#fff}
footer small{font-size:12px;color:var(--muted)}

.float-wa{position:fixed;right:26px;bottom:26px;z-index:500;width:58px;height:58px;border-radius:50%;background:linear-gradient(135deg,#25d366,#075e54);display:flex;align-items:center;justify-content:center;font-size:28px;box-shadow:0 8px 28px rgba(37,211,102,.5);transition:.25s}
.float-wa:hover{transform:scale(1.12)}

.reveal{opacity:0;transform:translateY(28px);transition:opacity .65s ease,transform .65s ease}
.reveal.visible{opacity:1;transform:none}

@media(max-width:1024px){
nav{padding:14px 28px}
header{grid-template-columns:1fr;text-align:center;padding:120px 32px 80px}
.hero-chip,.hero-btns,.hero-stack{justify-content:center;display:flex}
.hero-sub{margin:0 auto 36px}
.hero-visual{order:-1;margin-bottom:24px}
.sec,#pricing,#contact,footer{padding-left:32px;padding-right:32px}
#about{grid-template-columns:1fr;padding:80px 32px}
.services-grid,.projects-grid,.testi-grid,.pricing-grid{grid-template-columns:1fr 1fr}
.contact-wrap{grid-template-columns:1fr}
}
@media(max-width:640px){
nav{padding:12px 18px}
.nav-links{display:none}
header,.sec,#pricing,#contact,#about,footer{padding-left:18px;padding-right:18px}
header{padding-top:100px;padding-bottom:60px}
#about{padding:60px 18px}
.services-grid,.projects-grid,.testi-grid,.pricing-grid{grid-template-columns:1fr}
.photo-wrap{width:100%;max-width:300px;margin:0 auto}
.photo-ring img{height:340px}
.fcard-stat{left:-10px}
.fcard-avail{right:-10px}
.fcard-exp{right:-10px}
footer{flex-direction:column;gap:12px;text-align:center;padding:24px 18px}
}
</style>

</head>  
<body>  
<div class="mesh"></div>  <!-- NAV -->  <nav>  
  <div class="nav-logo">DEEPANSHU</div>  
  <div class="nav-links">  
    <a href="#services">Services</a>  
    <a href="#about">About</a>  
    <a href="#projects">Work</a>  
    <a href="#pricing">Pricing</a>  
    <a href="#contact">Contact</a>  
  </div>  
  <a href="#contact" class="nav-cta">Hire Me →</a>  
</nav>  <!-- HERO -->  <header>  
  <div>  
    <div class="hero-chip"><span class="dot"></span>Available for Projects</div>  
    <h1 class="hero-title">  
      BUILDING<br>  
      <span class="grad">PREMIUM</span><br>  
      WEBSITES  
    </h1>  
    <p class="hero-sub">I craft high-converting, blazing-fast websites that make your business look outstanding online. Clean code. Modern design. Real results.</p>  
    <div class="hero-btns">  
      <a href="#contact" class="btn btn-grad">Let's Build Together →</a>  
      <a href="#projects" class="btn btn-outline">View My Work</a>  
    </div>  
    <div class="hero-stack">  
      <span class="stack-pill">HTML5</span>  
      <span class="stack-pill">CSS3</span>  
      <span class="stack-pill">JavaScript</span>  
      <span class="stack-pill">WordPress</span>  
      <span class="stack-pill">SEO Ready</span>  
      <span class="stack-pill">Responsive</span>  
    </div>  
  </div>  
  <div class="hero-visual">  
    <div class="photo-wrap">  
      <div class="fcard fcard-avail"><span class="dot2"></span>Open to Work</div>  
      <div class="photo-ring">  
        <img src="Screenshot_2025-01-22-19-45-09-10_92460851df6f172a4592fca41cc2d2e6.jpg" alt="Deepanshu"  
          onerror="this.parentElement.style.minHeight='420px';this.style.display='none'"/>  
      </div>  
      <div class="fcard fcard-stat">  
        <div class="big">15+</div>  
        <div class="tiny">Projects Done</div>  
      </div>  
      <div class="fcard fcard-exp">  
        <div class="big2">10+</div>  
        <div class="tiny">Happy Clients</div>  
      </div>  
    </div>  
  </div>  
</header>  <!-- SERVICES -->  <section id="services" class="sec">  
  <div class="sec-inner">  
    <div class="sec-label" style="color:var(--violet-light)"><span class="bar" style="background:var(--g1)"></span>What I Offer</div>  
    <h2 class="sec-title">MY <span class="g1t">SERVICES</span></h2>  
    <div class="services-grid">  
      <div class="svc svc-1 reveal">  
        <div class="svc-icon" style="back