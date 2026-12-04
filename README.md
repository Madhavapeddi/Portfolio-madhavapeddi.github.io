<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sreevalli Madhavapeddi – Aspiring Data Analyst</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#05070F;--glass:rgba(14,26,66,.55);--edge:rgba(70,120,255,.32);--cyan:#19D3F5;--blue:#2F7BFF;--ink:#EAF0FF;--muted:#A3B2DA;--amber:#F5B82E;--red:#F0564F;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:dark;
}
html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 64px);scroll-behavior:smooth}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font:400 1rem/1.7 "Poppins",system-ui,sans-serif;background:radial-gradient(120% 55% at 50% 108%,#0A2C9E 0%,rgba(10,44,158,0) 62%) fixed,var(--bg)}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--bg);z-index:10}
h1,h2,h3{margin:0;line-height:1.15}
a{color:inherit}
a:focus-visible,button:focus-visible,input:focus-visible{outline:3px solid var(--cyan);outline-offset:3px}
code{font-family:"IBM Plex Mono",ui-monospace,monospace}
#prog{position:fixed;top:env(safe-area-inset-top,0px);left:0;height:3px;width:100%;transform-origin:left;transform:scaleX(0);background:linear-gradient(90deg,var(--blue),var(--cyan));z-index:12}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:11;background:rgba(5,7,15,.82);backdrop-filter:blur(10px)}
.bar{max-width:1120px;margin:0 auto;padding:14px 24px;display:flex;align-items:center;gap:20px;flex-wrap:wrap}
.logo{font-weight:700;font-size:1.2rem;text-decoration:none;margin-right:auto}
.bar nav{display:flex;gap:26px}
.bar nav a{text-decoration:none;color:var(--blue);font-size:.92rem;font-weight:500}
.bar nav a:hover{color:var(--cyan)}
.sec{max-width:1120px;margin:0 auto;padding:96px 24px 0}
.hero{display:grid;grid-template-columns:minmax(0,1.15fr) minmax(0,1fr);gap:56px;align-items:center;padding-top:72px}
.badge{display:inline-flex;align-items:center;gap:10px;color:var(--blue);font-weight:500;font-size:.92rem}
.badge i{width:9px;height:9px;border-radius:50%;background:var(--blue);box-shadow:0 0 10px var(--blue)}
.hero h1{font-size:clamp(2.6rem,6.6vw,4.6rem);font-weight:700;letter-spacing:-.02em;margin:22px 0 8px}
.hero h1 em{font-style:normal;color:var(--cyan)}
.role{font-size:1.35rem;font-weight:400;color:var(--ink);min-height:1.8em;margin:0}
.cur{display:inline-block;width:2px;height:1.1em;background:var(--cyan);margin-left:3px;vertical-align:-3px;animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.bio{max-width:56ch;color:var(--ink);margin:18px 0 0;font-size:.98rem}
.chips{display:flex;flex-wrap:wrap;gap:8px;margin-top:18px}
.chips span{font-size:.82rem;padding:3px 12px;border-radius:99px;border:1px solid var(--edge);color:var(--cyan);background:rgba(25,211,245,.07)}
.btns{display:flex;gap:14px;margin-top:30px;flex-wrap:wrap}
.btn{display:inline-block;text-decoration:none;font:600 .95rem "Poppins",sans-serif;padding:12px 28px;border-radius:99px;border:1.5px solid var(--edge);color:var(--cyan);background:none;cursor:pointer;transition:transform .2s,box-shadow .2s}
.btn.p{background:linear-gradient(90deg,#11C4EE,#19D3F5);border-color:transparent;color:#03121A}
.btn:hover{transform:translateY(-2px);box-shadow:0 8px 26px rgba(25,211,245,.28)}
.photo{justify-self:center;width:min(340px,76vw);aspect-ratio:1;border-radius:50%;border:3px solid rgba(47,123,255,.7);box-shadow:0 0 0 12px rgba(47,123,255,.12),0 0 90px rgba(47,123,255,.5);display:grid;place-items:center;overflow:hidden;background:linear-gradient(145deg,#0E2A7A,#0A1747 60%,#0F5C8A);font-weight:700;font-size:5.5rem;color:var(--cyan);letter-spacing:-.02em}
.photo img{width:100%;height:100%;object-fit:cover}
.head{text-align:center;margin-bottom:44px}
.eb{display:block;color:var(--blue);font-weight:600;font-size:.82rem;letter-spacing:.12em;text-transform:uppercase;margin-bottom:8px}
h2{font-size:clamp(1.9rem,4vw,2.6rem);font-weight:700}
h2::after{content:"";display:block;width:56px;height:4px;border-radius:2px;background:linear-gradient(90deg,var(--blue),var(--cyan));margin:14px auto 0}
.card,.proj,.demo,.ct{background:var(--glass);border:1.5px solid var(--edge);border-radius:18px;box-shadow:0 0 30px rgba(47,123,255,.12) inset,0 12px 40px rgba(0,0,0,.35)}
.gl{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:18px}
.gl div{text-align:center;padding:22px 16px}
.gl b{display:block;font-size:2.6rem;font-weight:700;color:var(--cyan);line-height:1.1}
.gl span{color:var(--muted);font-size:.9rem}
.grid3{display:grid;grid-template-columns:repeat(auto-fit,minmax(270px,1fr));gap:22px}
.card{padding:26px}
.card h3{display:flex;align-items:center;gap:12px;font-size:1.1rem;margin-bottom:18px}
.ic{display:inline-grid;place-items:center;width:42px;height:42px;border-radius:12px;background:rgba(47,123,255,.22);font-size:1.15rem;flex:none}
.card ul{list-style:none;margin:0;padding:0}
.card li{padding:9px 0;border-bottom:1px solid rgba(70,120,255,.16);display:flex;align-items:center;gap:10px}
.card li:last-child{border:0}
.card li::before{content:"";width:7px;height:7px;border-radius:50%;background:var(--cyan);box-shadow:0 0 8px var(--cyan);flex:none}
.card p{margin:0;color:var(--muted);font-size:.95rem}
.card a{color:inherit;text-decoration:underline;text-decoration-color:var(--edge);text-underline-offset:4px}
.card a:hover{color:var(--cyan);text-decoration-color:var(--cyan)}
.card .when{color:var(--cyan);font-size:.85rem;margin:-8px 0 10px 54px}
.proj{padding:28px;border-top:5px solid var(--amber);margin-bottom:24px}
.proj.b{border-top-color:var(--red)}
.proj .ic{width:48px;height:48px;font-size:1.4rem;background:var(--amber);margin-bottom:16px}
.proj.b .ic{background:var(--red)}
.proj h3{font-size:1.4rem}
.kind{color:var(--blue);font-size:.8rem;font-weight:500;text-transform:uppercase;letter-spacing:.05em;margin:8px 0 12px}
.sum{font-weight:500;margin:0 0 16px;max-width:64ch}
.steps{display:flex;flex-wrap:wrap;gap:6px 0;margin-bottom:16px;font-size:.76rem}
.steps span{border:1px solid var(--edge);padding:2px 10px;border-radius:6px;margin-right:20px;position:relative;font-family:"IBM Plex Mono",monospace;color:var(--cyan)}
.steps span:not(:last-child)::after{content:"";position:absolute;right:-16px;top:50%;width:12px;border-top:2px solid var(--blue)}
.proj ul{margin:0;padding-left:20px;max-width:74ch;color:var(--muted)}
.proj li{margin-bottom:8px}
.tags{display:flex;flex-wrap:wrap;gap:8px;margin-top:16px}
.tags span{font-size:.8rem;color:var(--blue);background:rgba(47,123,255,.12);padding:2px 12px;border-radius:99px}
.demo{border-top:5px solid var(--cyan);overflow:hidden}
.demo .top{padding:16px 22px;border-bottom:1px solid var(--edge);display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap}
.demo .top b{font-weight:600}.demo .top span{color:var(--muted);font-size:.85rem}
.rows{min-height:250px;padding:8px 22px}
.row{display:grid;grid-template-columns:minmax(0,1fr) auto;gap:2px 12px;padding:10px 0;border-bottom:1px dashed rgba(70,120,255,.25);align-items:center}
.row:last-child{border:0}
.raw{font-size:.72rem;color:var(--muted);overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.tpl{grid-column:1/-1;font-size:.78rem;overflow-wrap:anywhere;color:var(--ink)}
.id{grid-row:1;grid-column:2;background:var(--cyan);color:#03121A;border-radius:6px;padding:1px 10px;font:500 .85rem "IBM Plex Mono",monospace}
.row.new .id{animation:pop .35s cubic-bezier(.3,1.6,.5,1)}
@keyframes pop{from{transform:scale(.4);opacity:0}}
.stat{padding:0 22px 14px;font-size:.82rem;color:var(--muted)}
.try{display:flex;gap:10px;padding:14px 22px;border-top:1px solid var(--edge)}
.try input{flex:1;min-width:0;font:400 .85rem "IBM Plex Mono",monospace;padding:10px 14px;border:1.5px solid var(--edge);border-radius:99px;background:rgba(5,7,15,.6);color:var(--ink)}
.try .btn{padding:8px 22px}
.cts{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:20px;max-width:900px;margin:0 auto}
.ct{display:flex;flex-direction:column;align-items:center;gap:14px;padding:30px 16px;text-decoration:none;font:500 1rem "Poppins",sans-serif;color:var(--ink);cursor:pointer;transition:transform .2s,border-color .2s}
.ct:hover{transform:translateY(-4px);border-color:var(--cyan)}
.ct .ic{width:54px;height:54px;border-radius:50%;background:#1B4FE0;font-weight:700;font-size:1.1rem}
.lede{text-align:center;max-width:54ch;margin:-16px auto 36px;color:var(--muted)}
footer{max-width:1120px;margin:0 auto;padding:64px 24px 40px;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;color:var(--muted);font-size:.88rem}
footer b{color:var(--cyan);font-weight:600}
.js .rv{opacity:0;transform:translateY(24px);transition:opacity .6s ease,transform .6s ease;transition-delay:calc(var(--i,0)*90ms)}
.js .rv.in{opacity:1;transform:none}
#net{position:fixed;inset:0;width:100%;height:100%;z-index:-1;pointer-events:none}
#glow{position:fixed;left:0;top:0;width:520px;height:520px;margin:-260px 0 0 -260px;border-radius:50%;background:radial-gradient(circle,rgba(47,123,255,.16),transparent 65%);pointer-events:none;z-index:-1;opacity:0;transition:opacity .3s}
@media (hover:none){#glow{display:none}}
@property --a{syntax:"<angle>";inherits:false;initial-value:0deg}
.photo{position:relative;transition:transform .15s ease-out;animation:pulse 4s ease-in-out infinite}
.photo::after{content:"";position:absolute;inset:0;border-radius:50%;padding:5px;background:conic-gradient(from var(--a),transparent 0 55%,var(--cyan) 85%,transparent);-webkit-mask:linear-gradient(#000 0 0) content-box,linear-gradient(#000 0 0);-webkit-mask-composite:xor;mask-composite:exclude;animation:spin 5s linear infinite;pointer-events:none}
@keyframes spin{to{--a:360deg}}
@keyframes pulse{50%{box-shadow:0 0 0 12px rgba(47,123,255,.18),0 0 120px rgba(47,123,255,.7)}}
@supports ((-webkit-background-clip:text) or (background-clip:text)){.hero h1 em{color:transparent;background:linear-gradient(90deg,var(--cyan),#8DB4FF,var(--cyan));background-size:220% 100%;-webkit-background-clip:text;background-clip:text;animation:shim 5s linear infinite}}
@keyframes shim{to{background-position:-220% 0}}
.btn.p{position:relative;overflow:hidden}
.btn.p::after{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 30%,rgba(255,255,255,.55) 50%,transparent 70%);transform:translateX(-130%);pointer-events:none}
.btn.p:hover::after{transform:translateX(130%);transition:transform .7s}
.card,.proj,.demo,.ct{position:relative}
.card::before,.proj::before,.demo::before,.ct::before{content:"";position:absolute;inset:0;border-radius:inherit;pointer-events:none;opacity:0;transition:opacity .25s;background:radial-gradient(260px circle at var(--mx,50%) var(--my,50%),rgba(25,211,245,.16),transparent 70%)}
.card:hover::before,.proj:hover::before,.demo:hover::before,.ct:hover::before{opacity:1}
.bar nav a.on{color:var(--cyan)}
.js .head.rv h2::after{width:0;transition:width .8s .35s ease}
.js .head.rv.in h2::after{width:56px}
.js .card.rv li{opacity:0;transform:translateX(-12px);transition:opacity .45s ease,transform .45s ease;transition-delay:calc(var(--k,0)*70ms + 350ms)}
.js .card.rv.in li{opacity:1;transform:none}
@media (max-width:860px){
  .hero{grid-template-columns:1fr;padding-top:40px;gap:36px}
  .photo{order:-1;width:min(240px,64vw);font-size:3.6rem}
  .bar nav{gap:16px;order:3;width:100%;overflow-x:auto}
  .sec{padding-top:72px}
  .card .when{margin-left:0}
}
@media (prefers-reduced-motion:reduce){.cur,.row.new .id,.photo,.photo::after,.hero h1 em{animation:none}#net,#glow{display:none}html{scroll-behavior:auto}.btn:hover,.ct:hover{transform:none}}
</style>
</head>
<body>
<div id="prog"></div>
<canvas id="net" aria-hidden="true"></canvas>
<div id="glow"></div>
<header><div class="bar">
  <a class="logo" href="#about">Sreevalli</a>
  <nav aria-label="Sections"><a href="#about">About</a><a href="#skills">Skills</a><a href="#projects">Projects</a><a href="#credentials">Credentials</a><a href="#education">Education</a><a href="#contact">Contact</a></nav>
</div></header>

<main>
<section class="sec hero" id="about">
  <div>
    <span class="badge"><i></i>Available for opportunities</span>
    <h1>Hi, I’m <em>Sreevalli</em></h1>
    <p class="role"><span id="typed">Aspiring Data Analyst</span></p>
    <p class="bio">Final-year Master of Computer Applications (MCA) candidate awaiting final results, with a Bachelor of Computer Applications degree and hands-on academic project experience in Python, SQL, data preprocessing, machine learning, and data visualization. Familiar with Excel and Power BI, with an interest in entry-level Data Analyst, Reporting Analyst, and Data Analyst Trainee roles.</p>
    <div class="chips"><span>Python</span><span>SQL</span><span>Excel</span><span>Power BI</span></div>
    <div class="btns"><a class="btn p" href="#projects">View Projects</a><a class="btn" href="#contact">Get in Touch</a></div>
  </div>
  <div class="photo" id="photo" role="img" aria-label="Sreevalli Madhavapeddi">SM</div>
</section>

<section class="sec" style="padding-top:64px">
  <div class="gl">
    <div class="card"><b data-n="2">2</b><span>machine-learning projects</span></div>
    <div class="card"><b data-n="6">6</b><span>log datasets in my MCA project</span></div>
    <div class="card"><b data-n="4">4</b><span>ML algorithms in the rainfall project</span></div>
  </div>
</section>

<section class="sec" id="skills">
  <div class="head"><span class="eb">Expertise</span><h2>Skills &amp; Competencies</h2></div>
  <div class="grid3">
    <div class="card"><h3><span class="ic">📊</span>Data analysis</h3><ul><li>Data preprocessing</li><li>Machine learning</li><li>Data visualization</li></ul></div>
    <div class="card"><h3><span class="ic">🐍</span>Languages</h3><ul><li>Python</li><li>SQL</li><li>Java</li><li>C</li><li>HTML/CSS</li></ul></div>
    <div class="card"><h3><span class="ic">🛠️</span>Tools</h3><ul><li>Excel</li><li>Power BI</li><li>Git</li><li>Google Cloud Platform</li><li>Visual Studio</li><li>PyCharm</li></ul></div>
    <div class="card"><h3><span class="ic">📚</span>Libraries &amp; frameworks</h3><ul><li>pandas</li><li>NumPy</li><li>Matplotlib</li><li>Flask</li><li>FastAPI</li><li>React</li><li>Node.js</li></ul></div>
  </div>
</section>

<section class="sec" id="projects">
  <div class="head"><span class="eb">Work</span><h2>Key Projects</h2></div>
  <article class="proj">
    <span class="ic">🧾</span>
    <h3>Log File Classification Using Template Mining and Machine Learning</h3>
    <div class="kind">MCA academic project, Jul 2024 – Present</div>
    <p class="sum">Turns long system logs into short event IDs and classifies them with machine learning, served through a Flask web app.</p>
    <div class="steps"><span>Raw logs</span><span>Template</span><span>Event ID</span><span>TF-IDF</span><span>SMOTE</span><span>Classifier</span><span>Flask app</span></div>
    <ul>
      <li>Designed and implemented an event-ID-based log classification system that converts verbose software log messages into compact identifiers, reducing log file size and accelerating downstream processing.</li>
      <li>Built a complete ML pipeline covering data ingestion from six real-world log sources (HDFS, OpenSSH, BGL, HPC, Proxifier and Health App), TF-IDF feature extraction, and SMOTE-based class balancing to handle imbalanced log categories.</li>
      <li>Developed a Flask web application with secure admin login, log-file upload and real-time classification of new log data through a browser interface.</li>
      <li>Evaluated models with accuracy, precision, recall and F1-score, and presented results with class-distribution charts, algorithm comparison graphs and confusion matrices.</li>
    </ul>
    <div class="tags"><span>Python</span><span>Flask</span><span>TF-IDF</span><span>SMOTE</span><span>Machine learning</span></div>
  </article>
  <article class="proj b">
    <span class="ic">🌧️</span>
    <h3>Rainfall Prediction Using Machine Learning</h3>
    <div class="kind">BCA academic project, Jul 2021 – May 2024</div>
    <p class="sum">Classifies rainfall into four categories (No Rain, Drizzle, Moderate Rains, Heavy Rains) from weather data using four machine-learning algorithms.</p>
    <div class="steps"><span>UCI weather data</span><span>Clean</span><span>Encode</span><span>Scale</span><span>4 models</span><span>Matplotlib</span></div>
    <ul>
      <li>Built a rainfall prediction system using supervised classifiers (Logistic Regression, KNN, Random Forest and Decision Tree) trained on real-world meteorological data from the UCI repository.</li>
      <li>Preprocessed raw weather data by handling missing values, encoding categorical fields and applying feature scaling, then classified precipitation into four categories per IMD guidelines.</li>
      <li>Visualized weather trends and classification outcomes with Matplotlib, including multi-parameter scatter plots and color-coded rainfall-category comparisons to support model evaluation.</li>
    </ul>
    <div class="tags"><span>Python</span><span>Matplotlib</span><span>Random Forest</span><span>Logistic Regression</span><span>KNN</span><span>Decision Tree</span></div>
  </article>
  <div class="demo" aria-label="Log classifier demo">
    <div class="top"><b>Try it: log classifier</b><span>a small demo of the template idea from my MCA project</span></div>
    <div class="rows" id="rows" aria-live="polite"></div>
    <div class="stat" id="stat">Each log line is reduced to a template and a short event ID.</div>
    <div class="try"><input id="inp" type="text" placeholder="Paste a log line and classify it" aria-label="Log line"><button class="btn p" id="go" type="button">Classify</button></div>
  </div>
</section>

<section class="sec" id="credentials">
  <div class="head"><span class="eb">Credentials</span><h2>Internship &amp; Certifications</h2></div>
  <div class="grid3">
    <div class="card"><h3><span class="ic">☁️</span>AI-Powered Cloud Engineer Virtual Internship</h3><div class="when">Jan 2026 – Mar 2026</div><p>Cloud infrastructure, AI integration, DevOps and automation, serverless architecture.</p></div>
    <div class="card"><h3><span class="ic">📈</span>Deloitte Data Analytics Simulation</h3><p>Analyze data, spreadsheets, manage risks.</p></div>
    <div class="card"><h3><span class="ic">🔬</span>Cisco Data Science</h3><p>Data collection and storage, visualization, basics of Python.</p></div>
    <div class="card"><h3><span class="ic">🤖</span>Cisco Introduction to Modern AI and Generative AI</h3><p>AI tool proficiency, data extraction, content automation.</p></div>
    <div class="card"><h3><span class="ic">🎓</span><a href="https://learn.masaischool.com/course/396" target="_blank" rel="noopener">Certification in AI &amp; ML (Launchpad)</a></h3><p>by <a href="https://learn.masaischool.com/course/396" target="_blank" rel="noopener">Vishlesan i-Hub, IIT Patna</a></p></div>
  </div>
</section>

<section class="sec" id="education">
  <div class="head"><span class="eb">Background</span><h2>Education</h2></div>
  <div class="grid3" style="grid-template-columns:repeat(auto-fit,minmax(300px,1fr))">
    <div class="card"><h3><span class="ic">🎓</span>Master of Computer Applications (MCA)</h3><div class="when">S.R.K Institute of Technology, Vijayawada · Jul 2024 – May 2026 · results awaited</div><p>Academic project work in Python, SQL, data preprocessing, machine learning and data visualization.</p></div>
    <div class="card"><h3><span class="ic">📘</span>Bachelor of Computer Applications (BCA)</h3><div class="when">Krishna University, Vijayawada · Jul 2021 – May 2024</div><p>Built a rainfall prediction project using machine learning.</p></div>
  </div>
</section>

<section class="sec" id="contact">
  <div class="head"><span class="eb">Let’s connect</span><h2>Get in Touch</h2></div>
  <p class="lede">I’m looking for entry-level Data Analyst, Reporting Analyst and Data Analyst Trainee roles. If you have an opening or a project, send me a message.</p>
  <div class="cts">
    <a class="ct" href="https://www.linkedin.com/in/sreevalli-madhavapeddi-926853280/" target="_blank" rel="noopener"><span class="ic">in</span>LinkedIn</a>
    <a class="ct" href="https://github.com/Madhavapeddi" target="_blank" rel="noopener"><span class="ic">&lt;/&gt;</span>GitHub</a>
    <a class="ct" href="mailto:madhavapeddisrivalli@gmail.com"><span class="ic">@</span>Email</a>
    <button class="ct" id="copy" type="button"><span class="ic">⧉</span><span id="cpl">Copy email</span></button>
  </div>
</section>
</main>
<footer><b>Sreevalli</b><span>© <span id="yr"></span> Sreevalli Madhavapeddi. All rights reserved.</span></footer>

<script>
const PHOTO = "data:image/jpeg;base64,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";
const MAIL = "madhavapeddisrivalli@gmail.com";
const reduceMotion = matchMedia("(prefers-reduced-motion: reduce)").matches;
document.getElementById("yr").textContent = new Date().getFullYear();
if (PHOTO) document.getElementById("photo").innerHTML = '<img alt="Sreevalli Madhavapeddi" src="' + PHOTO.replace(/"/g, "") + '">';

/* scroll progress */
const prog = document.getElementById("prog");
function onScroll() { const h = document.documentElement, m = h.scrollHeight - h.clientHeight; prog.style.transform = "scaleX(" + (m > 0 ? h.scrollTop / m : 0) + ")"; }
addEventListener("scroll", onScroll, { passive: true }); onScroll();

/* reveal + count-up */
function countUp(b) {
  const n = +b.dataset.n; let t0 = null;
  function f(t) { if (t0 === null) t0 = t; const p = Math.min((t - t0) / 900, 1); b.textContent = Math.round(n * p); if (p < 1) requestAnimationFrame(f); }
  requestAnimationFrame(f);
}
if ("IntersectionObserver" in window && !reduceMotion) {
  document.documentElement.classList.add("js");
  document.querySelectorAll("[data-n]").forEach(b => { b.textContent = "0"; });
  const rio = new IntersectionObserver(es => es.forEach(e => {
    if (!e.isIntersecting) return;
    const el = e.target; rio.unobserve(el); el.classList.add("in");
    const b = el.querySelector("[data-n]"); if (b) countUp(b);
    setTimeout(() => el.classList.remove("rv", "in"), 1400);
  }), { threshold: .12 });
  document.querySelectorAll(".head,.card,.proj,.demo,.ct,.lede").forEach(el => {
    el.style.setProperty("--i", [...el.parentNode.children].indexOf(el) % 4);
    el.classList.add("rv"); rio.observe(el);
  });
}

/* role typewriter: cycles target roles once, then settles */
if (!reduceMotion) {
  const typed = document.getElementById("typed");
  const cur = document.createElement("span"); cur.className = "cur"; typed.after(cur);
  const roles = ["Reporting Analyst", "Data Analyst Trainee", "Aspiring Data Analyst"];
  let k = 0, txt = typed.textContent, mode = "wait";
  (function step() {
    if (mode === "wait") { mode = "del"; return setTimeout(step, 2400); }
    if (mode === "del") { if (txt.length) { txt = txt.slice(0, -1); typed.textContent = txt; return setTimeout(step, 35); } mode = "type"; return setTimeout(step, 250); }
    const w = roles[k];
    if (txt.length < w.length) { txt = w.slice(0, txt.length + 1); typed.textContent = txt; return setTimeout(step, 70); }
    k++; if (k >= roles.length) { cur.remove(); return; }
    mode = "wait"; setTimeout(step, 0);
  })();
}

/* log template mining demo */
const SAMPLES = [
  "081109 203518 143 INFO dfs.DataNode$DataXceiver: Receiving block blk_-1608999687919862906 src: /10.250.19.102:54106",
  "Failed password for root from 173.234.31.186 port 38926 ssh2",
  "Failed password for root from 202.100.179.208 port 41022 ssh2",
  "Accepted password for admin from 10.0.0.5 port 22 ssh2",
  "081109 203519 145 INFO dfs.DataNode$DataXceiver: Receiving block blk_5271302884518421 src: /10.250.14.224:42420"
];
const tpl = new Map(); let lines = 0;
const rows = document.getElementById("rows"), stat = document.getElementById("stat");
function mine(line) {
  const t = line.replace(/blk_-?\d+/g, "blk_<*>").replace(/\b\d{1,3}(\.\d{1,3}){3}(:\d+)?\b/g, "<*>").replace(/0x[0-9a-f]+/gi, "<*>").replace(/\b\d+\b/g, "<*>");
  if (!tpl.has(t)) tpl.set(t, "E" + (tpl.size + 1));
  return { t, id: tpl.get(t) };
}
function add(line) {
  line = line.trim(); if (!line) return;
  const r = mine(line); lines++;
  const row = document.createElement("div"); row.className = "row new";
  const raw = document.createElement("code"); raw.className = "raw"; raw.textContent = line; raw.title = line;
  const id = document.createElement("span"); id.className = "id"; id.textContent = r.id;
  const tp = document.createElement("code"); tp.className = "tpl"; tp.textContent = r.t;
  row.append(raw, id, tp); rows.prepend(row);
  while (rows.children.length > 4) rows.lastChild.remove();
  stat.textContent = lines + " lines read, " + tpl.size + " distinct templates. Repeats share one ID.";
}
let si = 0, st = null;
function play() { if (si >= SAMPLES.length) return; add(SAMPLES[si++]); st = setTimeout(play, 1500); }
if (reduceMotion) { SAMPLES.slice(0, 3).forEach(add); } else { SAMPLES.slice(0, 1).forEach(add); si = 1; st = setTimeout(play, 1500); }
const inp = document.getElementById("inp");
function submit() { clearTimeout(st); si = SAMPLES.length; add(inp.value); inp.value = ""; }
document.getElementById("go").addEventListener("click", submit);
inp.addEventListener("keydown", e => { if (e.key === "Enter") submit(); });

/* network background: drifting data points that link up and react to the pointer */
const net = document.getElementById("net"), glow = document.getElementById("glow");
const mouse = { x: -999, y: -999 };
addEventListener("pointermove", e => {
  mouse.x = e.clientX; mouse.y = e.clientY;
  glow.style.opacity = 1; glow.style.transform = "translate(" + e.clientX + "px," + e.clientY + "px)";
}, { passive: true });
if (!reduceMotion) {
  const cx = net.getContext("2d"); let W = 0, H = 0, pts = [], raf;
  function size() {
    const d = Math.min(devicePixelRatio || 1, 2);
    W = innerWidth; H = innerHeight; net.width = W * d; net.height = H * d; cx.setTransform(d, 0, 0, d, 0, 0);
    const n = Math.round(Math.min(70, W * H / 18000));
    pts = Array.from({ length: n }, () => ({ x: Math.random() * W, y: Math.random() * H, vx: (Math.random() - .5) * .35, vy: (Math.random() - .5) * .35 }));
  }
  function frame() {
    cx.clearRect(0, 0, W, H);
    for (const p of pts) {
      p.x += p.vx; p.y += p.vy;
      if (p.x < 0 || p.x > W) p.vx *= -1;
      if (p.y < 0 || p.y > H) p.vy *= -1;
      cx.fillStyle = "rgba(120,190,255,.55)"; cx.beginPath(); cx.arc(p.x, p.y, 1.6, 0, 6.283); cx.fill();
    }
    for (let i = 0; i < pts.length; i++) {
      for (let j = i + 1; j < pts.length; j++) {
        const dx = pts[i].x - pts[j].x, dy = pts[i].y - pts[j].y, d2 = dx * dx + dy * dy;
        if (d2 < 14400) { cx.strokeStyle = "rgba(70,140,255," + (.28 * (1 - d2 / 14400)) + ")"; cx.beginPath(); cx.moveTo(pts[i].x, pts[i].y); cx.lineTo(pts[j].x, pts[j].y); cx.stroke(); }
      }
      const mx = pts[i].x - mouse.x, my = pts[i].y - mouse.y, md = mx * mx + my * my;
      if (md < 22500) { cx.strokeStyle = "rgba(25,211,245," + (.5 * (1 - md / 22500)) + ")"; cx.beginPath(); cx.moveTo(pts[i].x, pts[i].y); cx.lineTo(mouse.x, mouse.y); cx.stroke(); }
    }
    raf = requestAnimationFrame(frame);
  }
  size();
  addEventListener("resize", () => { if (innerWidth !== W) size(); });
  document.addEventListener("visibilitychange", () => { if (document.hidden) cancelAnimationFrame(raf); else raf = requestAnimationFrame(frame); });
  raf = requestAnimationFrame(frame);
}

/* card spotlight follows the pointer */
document.querySelectorAll(".card,.proj,.demo,.ct").forEach(el => el.addEventListener("pointermove", e => {
  const r = el.getBoundingClientRect();
  el.style.setProperty("--mx", (e.clientX - r.left) + "px"); el.style.setProperty("--my", (e.clientY - r.top) + "px");
}));

/* photo tilts toward the pointer */
const ph = document.getElementById("photo");
if (!reduceMotion && matchMedia("(hover: hover)").matches) {
  ph.addEventListener("pointermove", e => {
    const r = ph.getBoundingClientRect();
    const x = (e.clientX - r.left) / r.width - .5, y = (e.clientY - r.top) / r.height - .5;
    ph.style.transform = "perspective(800px) rotateY(" + (x * 14) + "deg) rotateX(" + (-y * 14) + "deg) scale(1.03)";
  });
  ph.addEventListener("pointerleave", () => { ph.style.transform = ""; });
}

/* list items cascade in, nav highlights the current section */
document.querySelectorAll(".card li").forEach(li => li.style.setProperty("--k", [...li.parentNode.children].indexOf(li)));
const navA = [...document.querySelectorAll(".bar nav a")];
const spy = new IntersectionObserver(es => es.forEach(e => {
  if (e.isIntersecting) navA.forEach(a => a.classList.toggle("on", a.getAttribute("href") === "#" + e.target.id));
}), { rootMargin: "-45% 0px -50% 0px" });
document.querySelectorAll("main section[id]").forEach(s => spy.observe(s));

/* copy email */
const cpl = document.getElementById("cpl");
document.getElementById("copy").addEventListener("click", () => {
  const done = m => { cpl.textContent = m; setTimeout(() => { cpl.textContent = "Copy email"; }, 2200); };
  try { navigator.clipboard.writeText(MAIL).then(() => done("Copied"), () => done(MAIL)); } catch (e) { done(MAIL); }
});
</script>
</body>
</html>
