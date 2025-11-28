<!DOCTYPE html>
<html lang="uz">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>Ismingiz | Devportfolio</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <style>
        :root{
            --bg:#000;--accent:#00ff41;--text:#c0ffdb;--glow:rgba(0,255,65,0.7);--card:rgba(10,30,20,0.9);
        }
        [data-theme="light"]{
            --bg:#0a1828;--accent:#00ff88;--text:#e0f8ff;--glow:rgba(0,255,136,0.6);--card:rgba(15,40,70,0.9);
        }
        *{margin:0;padding:0;box-sizing:border-box;}
        body{
            font-family:'JetBrains Mono',monospace;
            background:var(--bg);color:var(--text);
            font-size:14px;line-height:1.7;overflow-x:hidden;
            transition:all .5s;position:relative;
        }

        /* FO‘N: Tungi — Matrix, Kunduzgi — Yulduzlar */
        #matrix-bg{position:fixed;top:0;left:0;width:100%;height:100%;z-index:-2;}
        #stars-bg{position:fixed;top:0;left:0;width:100%;height:100%;z-index:-2;opacity:0;}
        [data-theme="light"] #matrix-bg{opacity:0;}
        [data-theme="light"] #stars-bg{opacity:1;}

        /* NORMAL NAVBAR — bir qatorda, o‘rtada emas */
        header{
            position:fixed;top:0;left:0;right:0;z-index:1000;
            background:rgba(0,0,0,0.9);backdrop-filter:blur(12px);
            padding:1rem 5%;display:flex;justify-content:space-between;align-items:center;
            border-bottom:2px solid var(--accent);box-shadow:0 4px 30px var(--glow);
            transition:all .5s;
        }
        [data-theme="light"] header{background:rgba(255,255,255,0.1);}

        .logo{font-size:1.8rem;font-weight:700;color:var(--accent);text-shadow:0 0 20px var(--accent);}

        .nav-links{
            display:flex;gap:2rem;align-items:center;
        }
        .nav-links a{
            color:var(--text);text-decoration:none;font-size:0.95rem;font-weight:600;
            padding:0.6rem 1.2rem;border-radius:40px;transition:all .4s;
        }
        .nav-links a:hover{
            background:var(--accent);color:#000;transform:translateY(-3px);
        }
        .nav-links a.active{
            background:var(--accent);color:#000;box-shadow:0 0 40px var(--glow);
        }

        .search-box{
            position:relative;
        }
        .search-box input{
            background:transparent;border:1.5px solid var(--accent);color:var(--text);
            padding:0.5rem 1rem 0.5rem 2.4rem;border-radius:40px;font-size:0.9rem;width:180px;
            outline:none;transition:all .4s;
        }
        .search-box input:focus{
            width:220px;background:rgba(0,255,136,0.1);box-shadow:0 0 30px var(--glow);
        }
        .search-box i{
            position:absolute;left:0.9rem;top:50%;transform:translateY(-50%);color:var(--accent);
        }

        .signup-btn{
            background:var(--accent);color:#000;padding:0.6rem 1.4rem;border-radius:40px;
            font-weight:700;font-size:0.9rem;cursor:pointer;transition:all .4s;
            box-shadow:0 0 30px var(--glow);
        }
        .signup-btn:hover{
            transform:scale(1.08);box-shadow:0 0 50px var(--glow);
        }

        .nav-right{
            display:flex;gap:1rem;align-items:center;
        }
        .nav-right select,.nav-right button{
            background:transparent;border:1.5px solid var(--accent);color:var(--accent);
            padding:0.5rem 1rem;border-radius:40px;cursor:pointer;font-size:0.85rem;
        }

        section{padding:120px 0;position:relative;z-index:2;}
        h2{text-align:center;font-size:3rem;color:var(--accent);text-shadow:0 0 40px var(--glow);margin-bottom:4rem;}

        #home{min-height:100vh;display:flex;align-items:center;justify-content:center;text-align:center;}
        .hero-content{
            padding:3rem 4rem;border:3px solid var(--accent);border-radius:30px;
            background:var(--card);backdrop-filter:blur(18px);max-width:900px;
            box-shadow:0 0 100px var(--glow);
        }
        .glitch{font-size:4.5rem;color:var(--accent);animation:glitch 5s infinite;}
        @keyframes glitch{0%,100%{text-shadow:0 0 25px var(--accent);}10%{text-shadow:-5px 0 #ff0044,5px 0 cyan;}}

        .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:5rem;max-width:1200px;margin:0 auto;padding:0 2rem;align-items:center;}
        .profile-card img{width:100%;max-width:380px;border-radius:25px;border:4px solid var(--accent);box-shadow:0 0 80px var(--glow);}

        .skills-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:2.5rem;max-width:1200px;margin:0 auto;padding:0 2rem;}
        .skill-card{background:var(--card);border:3px solid var(--accent);border-radius:25px;padding:2.5rem;text-align:center;transition:.5s;}
        .skill-card:hover{transform:translateY(-20px);box-shadow:0 0 100px var(--glow);}
        .skill-icon{font-size:3.5rem;color:var(--accent);margin-bottom:1rem;text-shadow:0 0 30px var(--accent);}

        .projects-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:3rem;max-width:1200px;margin:0 auto;padding:0 2rem;}
        .project-card{background:var(--card);border:3px solid var(--accent);border-radius:25px;overflow:hidden;transition:.5s;}
        .project-card:hover{transform:translateY(-20px);box-shadow:0 0 120px var(--glow);}
        .project-img{width:100%;height:200px;object-fit:cover;}

        #contact{padding:160px 0;min-height:90vh;display:flex;justify-content:center;align-items:center;}
        .contact-container{
            padding:4rem 3rem;max-width:800px;width:90%;background:var(--card);
            border:4px solid var(--accent);border-radius:40px;text-align:center;
            box-shadow:0 0 150px var(--glow);animation:float 8s ease-in-out infinite;
            backdrop-filter:blur(20px);
        }
        @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-40px)}}
        .contact-title{font-size:4rem;margin-bottom:2rem;}
        .contact-icon{font-size:4rem;color:var(--accent);margin:0 2rem;display:inline-block;transition:.6s;}
        .contact-icon:hover{transform:scale(1.6) rotate(360deg);text-shadow:0 0 100px var(--accent);}

        footer{padding:3rem;text-align:center;background:rgba(0,0,0,.9);color:var(--accent);font-size:1rem;}
    </style>
</head>
<body data-theme="dark">

    <canvas id="matrix-bg"></canvas>
    <canvas id="stars-bg"></canvas>

    <!-- NORMAL BIR QATORDA NAVBAR -->
    <header>
        <div class="logo">CYBERSEC</div>

        <div class="nav-links">
            <a href="#home" class="active" data-tr="Bosh sahifa">Bosh sahifa</a>
            <a href="#about" data-tr="Men haqimda">Men haqimda</a>
            <a href="#skills" data-tr="Malakalar">Malakalar</a>
            <a href="#projects" data-tr="Loyihalar">Loyihalar</a>
            <a href="#contact" data-tr="Aloqa">Aloqa</a>
        </div>

        <div class="search-box">
            <i class="fas fa-search"></i>
            <input type="text" placeholder="Qidiruv...">
        </div>

        <div class="nav-right">
            <button class="signup-btn">Ro‘yxatdan o‘tish</button>
            <select id="langSelect">
                <option value="uz">O‘zbek</option>
                <option value="en">English</option>
                <option value="ru">Русский</option>
            </select>
            <button id="themeToggle"><i class="fas fa-moon"></i> <span data-tr="Tungi">Tungi</span></button>
        </div>
    </header>

    <!-- HERO -->
    <section id="home">
        <div class="hero-content">
            <h1 class="glitch" data-tr="Sukhrob Rajabov">Sukhrob Rajabov</h1>
            <div class="typing" data-tr="Kiberxavfsizlik mutaxassisi • Telekommunikatsiya muhandisi • Frontend dasturchi">Kiberxavfsizlik mutaxassisi • Telekommunikatsiya muhandisi • Frontend dasturchi</div>
            <div style="margin:2.5rem 0;font-size:1.1rem;color:#00ff41;">
                <span>[ONLINE]</span> • <span>[FIREWALL: ACTIVE]</span> • <span style="color:#ffff00;">[SCANNING...]</span>
            </div>
            <div style="margin-top:3rem;">
                <a href="#" style="font-size:3rem;margin:0 1.5rem;color:var(--accent);"><i class="fab fa-github"></i></a>
                <a href="#" style="font-size:3rem;margin:0 1.5rem;color:var(--accent);"><i class="fab fa-telegram"></i></a>
                <a href="#" style="font-size:3rem;margin:0 1.5rem;color:var(--accent);"><i class="fab fa-linkedin"></i></a>
            </div>
        </div>
    </section>

    <!-- ABOUT -->
    <section id="about">
        <h2 data-tr="Men haqimda">Men haqimda</h2>
        <div class="about-grid">
            <div class="profile-card">
                <img src="/Users/Sarvar/Desktop/L/photo_2025-11-24_09-49-53.jpg" alt="Profil">
            </div>
            <div>
                <p style="font-size:1.2rem;line-height:1.9;" data-tr="about_text">
                    Salom! Men kiberxavfsizlik va frontend dasturlash bo‘yicha mutaxassisman.<br>
                    2+ yil tajriba • Telekommunikatsiya • Internet<br>
                </p>
            </div>
        </div>
    </section>

    <!-- SKILLS -->
    <section id="skills">
        <h2 data-tr="Malakalar">Malakalar</h2>
        <div class="skills-grid">
            <div class="skill-card"><i class="fas fa-terminal skill-icon"></i><h3>Kali Linux</h3></div>
            <div class="skill-card"><i class="fas fa-bug skill-icon"></i><h3>Burp Suite</h3></div>
            <div class="skill-card"><i class="fas fa-lock skill-icon"></i><h3>OWASP Top 10</h3></div>
            <div class="skill-card"><i class="fab fa-python skill-icon"></i><h3>Python</h3></div>
            <div class="skill-card"><i class="fas fa-shield-alt skill-icon"></i><h3>Pentesting</h3></div>
            <div class="skill-card"><i class="fas fa-code skill-icon"></i><h3>Secure Coding</h3></div>
        </div>
    </section>

    <!-- PROJECTS -->
    <section id="projects">
        <h2 data-tr="Loyihalar">Loyihalar</h2>
        <div class="projects-grid">
            <div class="project-card">
                <img src="https://via.placeholder.com/600x300/000/00ff41?text=XSS+SCANNER" class="project-img">
                <div style="padding:2rem;"><h3 style="color:var(--accent);">XSS Scanner</h3></div>
            </div>
            <div class="project-card">
                <img src="https://via.placeholder.com/600x300/000/00ff41?text=SECURE+AUTH" class="project-img">
                <div style="padding:2rem;"><h3 style="color:var(--accent);">Secure Auth</h3></div>
            </div>
            <div class="project-card">
                <img src="https://via.placeholder.com/600x300/000/00ff41?text=CTF+WRITEUPS" class="project-img">
                <div style="padding:2rem;"><h3 style="color:var(--accent);">CTF Writeups</h3></div>
            </div>
        </div>
    </section>

    <!-- CONTACT -->
    <section id="contact">
        <div class="contact-container">
            <h2 class="contact-title" data-tr="Bog‘lanish">Bog‘lanish</h2>
            <p style="font-size:1.6rem;margin:1.5rem 0;">Email: <strong style="color:var(--accent);">ismingiz@proton.me</strong></p>
            <p style="font-size:1.6rem;margin:1.5rem 0;">Telegram: <strong style="color:var(--accent);">@username</strong></p>
            <div style="margin-top:4rem;">
                <a href="#" class="contact-icon"><i class="fab fa-telegram"></i></a>
                <a href="#" class="contact-icon"><i class="fab fa-github"></i></a>
                <a href="#" class="contact-icon"><i class="fas fa-envelope"></i></a>
            </div>
        </div>
    </section>

    <footer><p>© 2025 Ismingiz — All systems secured</p></footer>

    <script>
        // Matrix (tungi)
        const mcanvas=document.getElementById('matrix-bg'),mctx=mcanvas.getContext('2d');
        mcanvas.width=innerWidth;mcanvas.height=innerHeight;
        const mchars="アイウエオカキクケコサシツテトナニヌネノハヒフヘホマミムメモヤユヨラリルレロワヲン0123456789",mfont=14,mcols=mcanvas.width/mfont,mdrops=Array(Math.floor(mcols)).fill(1);
        function matrix(){mctx.fillStyle='rgba(0,0,0,0.05)';mctx.fillRect(0,0,mcanvas.width,mcanvas.height);mctx.fillStyle='#00ff41';mctx.font=mfont+'px monospace';
        for(let i=0;i<mdrops.length;i++){let c=mchars[Math.floor(Math.random()*mchars.length)];mctx.fillText(c,i*mfont,mdrops[i]*mfont);if(mdrops[i]*mfont>mcanvas.height&&Math.random()>0.975)mdrops[i]=0;mdrops[i]++;}}setInterval(matrix,35);

        // Yulduzlar (kunduzgi)
        const scanvas=document.getElementById('stars-bg'),sctx=scanvas.getContext('2d');
        scanvas.width=innerWidth;scanvas.height=innerHeight;
        let stars=[];
        function createStars(){stars=[];for(let i=0;i<180;i++)stars.push({x:Math.random()*scanvas.width,y:Math.random()*scanvas.height,r:Math.random()*1.5+0.5,s:Math.random()*0.4+0.1,o:Math.random()*0.5+0.5});}
        function drawStars(){sctx.clearRect(0,0,scanvas.width,scanvas.height);
        sctx.fillStyle='rgba(0,255,136,0.9)';stars.forEach(s=>{sctx.globalAlpha=s.o;sctx.beginPath();sctx.arc(s.x,s.y,s.r,0,Math.PI*2);sctx.fill();s.y+=s.s;if(s.y>scanvas.height)s.y=0;});requestAnimationFrame(drawStars);}
        createStars();drawStars();

        // Tema
        const themeToggle=document.getElementById('themeToggle');
        const savedTheme=localStorage.getItem('theme')||'dark';
        document.body.setAttribute('data-theme',savedTheme);
        themeToggle.innerHTML=savedTheme==='light'?`<i class="fas fa-sun"></i> Kunduzgi`:`<i class="fas fa-moon"></i> Tungi`;
        themeToggle.onclick=()=>{const l=document.body.getAttribute('data-theme')==='light';document.body.setAttribute('data-theme',l?'dark':'light');themeToggle.innerHTML=l?`<i class="fas fa-moon"></i> Tungi`:`<i class="fas fa-sun"></i> Kunduzgi`;localStorage.setItem('theme',l?'dark':'light');};

        // 3 til
        const langSelect=document.getElementById('langSelect');
        const savedLang=localStorage.getItem('lang')||'uz';
        langSelect.value=savedLang;
        const tr={uz:{"Bosh sahifa":"Bosh sahifa","Men haqimda":"Men haqimda","Malakalar":"Malakalar","Loyihalar":"Loyihalar","Aloqa":"Aloqa","Tungi":"Tungi","Kunduzgi":"Kunduzgi","Ismingiz":"Ismingiz","Kiberxavfsizlik mutaxassisi • Axloqiy xaker":"Kiberxavfsizlik mutaxassisi • Axloqiy xaker","Bog‘lanish":"Bog‘lanish","about_text":"Salom! Men kiberxavfsizlik va xavfsiz dasturlash bo‘yicha mutaxassisman.<br>4+ yil tajriba • TryHackMe Top 1% • HackTheBox Pro Hacker<br>OWASP Top 10, MITRE ATT&CK, NIST standartlarini chuqur bilaman."},en:{"Bosh sahifa":"Home","Men haqimda":"About","Malakalar":"Skills","Loyihalar":"Projects","Aloqa":"Contact","Tungi":"Dark","Kunduzgi":"Light","Ismingiz":"Your Name","Kiberxavfsizlik mutaxassisi • Axloqiy xaker":"Cybersecurity Expert • Ethical Hacker","Bog‘lanish":"Contact","about_text":"Hi! I'm a cybersecurity and secure development specialist.<br>4+ years experience • TryHackMe Top 1% • HackTheBox Pro Hacker<br>Deep knowledge of OWASP Top 10, MITRE ATT&CK, NIST."},ru:{"Bosh sahifa":"Главная","Men haqimda":"О себе","Malakalar":"Навыки","Loyihalar":"Проекты","Aloqa":"Контакты","Tungi":"Тёмная","Kunduzgi":"Светлая","Ismingiz":"Ваше имя","Kiberxavfsizlik mutaxassisi • Axloqiy xaker":"Специалист по кибербезопасности • Этический хакер","Bog‘lanish":"Контакты","about_text":"Привет! Я специалист по кибербезопасности и безопасной разработке.<br>4+ года опыта • TryHackMe Top 1% • HackTheBox Pro Hacker<br>Глубокие знания OWASP Top 10, MITRE ATT&CK, NIST."}};
        function translate(l){document.querySelectorAll('[data-tr]').forEach(e=>{const k=e.getAttribute('data-tr');if(tr[l]&&tr[l][k])e.innerHTML=tr[l][k];});document.querySelectorAll('.nav-links a').forEach(a=>{const k=a.getAttribute('data-tr');if(tr[l]&&tr[l][k])a.textContent=tr[l][k];});localStorage.setItem('lang',l);}
        langSelect.onchange=()=>translate(langSelect.value);translate(savedLang);

        // Navbar active
        window.addEventListener('scroll',()=>{let c='';document.querySelectorAll('section').forEach(s=>{if(scrollY>=s.offsetTop-150)c=s.id;});
        document.querySelectorAll('.nav-links a').forEach(a=>{a.classList.remove('active');if(a.getAttribute('href')===`#${c}`)a.classList.add('active');});});

        window.addEventListener('resize',()=>{mcanvas.width=innerWidth;mcanvas.height=innerHeight;scanvas.width=innerWidth;scanvas.height=innerHeight;createStars();});
    </script>
</body>
</html>
