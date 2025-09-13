<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>My Design Page</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f1724; --card:#0b1220; --accent:#7c3aed; --muted:#94a3b8; --glass: rgba(255,255,255,0.05);
      --radius:16px; --maxw:1100px;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,Arial;background:linear-gradient(180deg,#071022 0%,var(--bg) 100%);color:#e6eef8}
    .container{max-width:var(--maxw);margin:36px auto;padding:24px}

    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:46px;height:46px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#4f46e5);display:flex;align-items:center;justify-content:center;font-weight:700}
    nav a{color:var(--muted);text-decoration:none;margin-left:16px;font-weight:600}

    .hero{display:grid;grid-template-columns:1fr 420px;gap:28px;margin-top:28px;align-items:center}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));border-radius:var(--radius);padding:28px;box-shadow:0 6px 30px rgba(2,6,23,0.7)}
    h1{margin:0 0 12px 0;font-size:34px}
    p.lead{color:var(--muted);margin:0 0 18px}
    .cta{display:flex;gap:12px}
    .btn{background:var(--accent);color:white;padding:10px 16px;border-radius:12px;border:0;cursor:pointer;font-weight:600}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    .profile{display:flex;flex-direction:column;gap:14px;align-items:center}
    .avatar{width:100%;max-width:320px;border-radius:12px;overflow:hidden;background:var(--glass);padding:8px;text-align:center}
    .avatar img{width:100%;height:auto;display:block;border-radius:8px}

    .grid{margin-top:28px;display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
    .project{padding:18px;border-radius:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), rgba(255,255,255,0.02));min-height:140px}
    .project h3{margin:0 0 8px}
    .tags{display:flex;flex-wrap:wrap;gap:8px}
    .tag{font-size:12px;padding:6px 8px;border-radius:10px;background:rgba(255,255,255,0.03);color:var(--muted)}

    footer{margin-top:40px;text-align:center;color:var(--muted);font-size:14px}

    /* Responsive */
    @media (max-width:980px){
      .hero{grid-template-columns:1fr}
      .grid{grid-template-columns:repeat(2,1fr)}
    }
    @media (max-width:560px){
      .grid{grid-template-columns:1fr}
      header{flex-direction:column;align-items:flex-start}
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">DP</div>
        <div>
          <div style="font-weight:700">Design Page</div>
          <div style="font-size:12px;color:var(--muted)">Clean. Modern. Responsive.</div>
        </div>
      </div>
      <nav>
        <a href="#work">Work</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
      </nav>
    </header>

    <section class="hero">
      <div class="card">
        <h1>Hi — I'm a Designer / Developer</h1>
        <p class="lead">I create clean UI designs and simple interactive prototypes. This is a starter design page you can host on GitHub Pages — edit the content, replace images, and push to your repo.</p>
        <div class="cta">
          <button class="btn" onclick="openLink()">View my work</button>
          <button class="btn ghost" onclick="scrollToContact()">Get in touch</button>
        </div>

        <div style="margin-top:18px">
          <h4 style="margin:0 0 8px">Skills</h4>
          <div class="tags">
            <div class="tag">UI Design</div>
            <div class="tag">HTML</div>
            <div class="tag">CSS</div>
            <div class="tag">Responsive</div>
          </div>
        </div>
      </div>

      <aside class="profile card">
        <div class="avatar">
          <!-- Replace with your image file in the repo -->
          <img src="https://placehold.co/600x400?text=Your+Image" alt="Your image">
        </div>
        <div style="text-align:center">
          <div style="font-weight:700">Your Name</div>
          <div style="font-size:13px;color:var(--muted)">Designer • Front-end Dev</div>
        </div>
      </aside>
    </section>

    <section id="work" class="grid">
      <div class="project card">
        <h3>Project One</h3>
        <p style="color:var(--muted);margin:6px 0 12px">A short description of your project — what you built and which tools you used.</p>
        <div class="tags"><div class="tag">Web App</div><div class="tag">Prototype</div></div>
      </div>

      <div class="project card">
        <h3>Project Two</h3>
        <p style="color:var(--muted);margin:6px 0 12px">Another short description — show screenshots and a live link in your repo.</p>
        <div class="tags"><div class="tag">Design System</div><div class="tag">Figma</div></div>
      </div>

      <div class="project card">
        <h3>Project Three</h3>
        <p style="color:var(--muted);margin:6px 0 12px">Short summary of goals and outcomes.</p>
        <div class="tags"><div class="tag">HTML/CSS</div><div class="tag">Accessibility</div></div>
      </div>
    </section>

    <section id="about" class="card" style="margin-top:28px">
      <h3>About</h3>
      <p style="color:var(--muted)">Write a few sentences about yourself. Remove this placeholder and add your background, interests, and links to socials or a resume.</p>
    </section>

    <section id="contact" class="card" style="margin-top:18px">
      <h3>Contact</h3>
      <p style="color:var(--muted);margin-bottom:12px">Email: <a href="mailto:you@example.com">you@example.com</a></p>
      <p style="color:var(--muted)">Or add a contact form by replacing this section with a small form and a serverless submission endpoint (e.g. Netlify Forms, Formspree).</p>
    </section>

    <footer>
      <div>Made with ❤️ • Customize this template and publish to GitHub Pages.</div>
    </footer>
  </div>

  <script>
    function openLink(){
      document.getElementById('work').scrollIntoView({behavior:'smooth'});
    }
    function scrollToContact(){
      document.getElementById('contact').scrollIntoView({behavior:'smooth'});
    }
  </script>
</body>
</html>
