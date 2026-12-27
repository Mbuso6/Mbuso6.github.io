<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Mbuso Mahlangu | Profile</title>
<meta name="claude:search" content="An animated personal profile website for Mbuso Mahlangu with clickable views: a welcome screen, a flip card for studies, and interactive skill displays for public administration, international relations and data science.">
<link href="https://fonts.googleapis.com/css2?family=Libre+Franklin:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#e9ecef;--ink:#2f353d;--card:#fff;--navy:#5f6873;--gold:#89cff0;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#24282e;--ink:#eef2f5;--card:#333941;--navy:#5f6873}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#24282e;--ink:#eef2f5;--card:#333941;--navy:#5f6873}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.6 "Libre Franklin",Arial,sans-serif;overflow-x:hidden}
nav{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;padding:16px}
button{font:600 .95rem "Libre Franklin",Arial,sans-serif;cursor:pointer;border:2px solid var(--navy);background:var(--card);color:var(--ink);border-radius:99px;padding:8px 18px;transition:transform .2s,background .2s}
button:hover{transform:translateY(-2px)}
button:active{transform:scale(.98)}
button[aria-pressed="true"]{background:var(--gold);border-color:var(--gold);color:#14213d}
button:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
main{max-width:820px;margin:auto;padding:12px 20px 60px}
.view{display:none;text-align:center}
.view.on{display:block}
@keyframes in{from{opacity:0;transform:translateY(14px)}}
@keyframes pop{from{opacity:0;transform:translateY(6px)}}
.view.on>*{animation:in .6s cubic-bezier(.2,.7,.2,1) both}
.view.on>:nth-child(2){animation-delay:.08s}.view.on>:nth-child(3){animation-delay:.16s}.view.on>:nth-child(n+4){animation-delay:.24s}
h1{font-size:clamp(2.8rem,12vw,5.5rem);line-height:1;margin:24px 0}
h2{font-size:2rem;margin:10px 0}
.badge{width:150px;height:150px;margin:20px auto;border-radius:50%;background:var(--navy);color:#fff;border:8px solid var(--gold);display:grid;place-items:center;font-size:3rem;font-weight:800;cursor:pointer;padding:0}
.spin{animation:none}
.badge:hover{box-shadow:0 12px 30px #0004}
@keyframes spin{to{transform:rotate(360deg)}}
.flip{perspective:1000px;display:block;width:min(100%,460px);margin:24px auto;background:none;border:0;border-radius:0;padding:0}
.inner{display:grid;transition:transform .8s;transform-style:preserve-3d}
.face{grid-area:1/1;backface-visibility:hidden;padding:44px 24px;background:var(--card);color:var(--ink);border:6px double var(--gold);font-size:1.15rem}
.back{transform:rotateY(180deg);background:var(--navy);color:#fff}
.flip[aria-pressed="true"]{background:none}
.flip[aria-pressed="true"] .inner{transform:rotateY(180deg)}
.acc{text-align:left}
details{background:var(--card);border-left:8px solid var(--gold);margin:12px 0;padding:14px 18px}
summary{cursor:pointer;font-weight:600}
details[open] p{animation:in .4s both}
.orbit{position:relative;width:min(100%,360px);aspect-ratio:1;margin:auto}
.ring{position:absolute;inset:14%;border:2px dashed var(--gold);border-radius:50%}
.orbit button{position:absolute;width:112px;height:112px;border-radius:50%;padding:6px}
.orbit button:nth-of-type(1){left:calc(50% - 56px);top:0}
.orbit button:nth-of-type(2){right:0;top:calc(50% - 56px)}
.orbit button:nth-of-type(3){left:calc(50% - 56px);bottom:0}
.orbit button:nth-of-type(4){left:0;top:calc(50% - 56px)}
.note{min-height:3.5em;font-size:1.1rem}
.term{background:#3a4049;color:#bfe6fa;text-align:left;padding:20px;border-radius:12px;font-family:Consolas,monospace;min-height:180px;overflow-wrap:anywhere}
.row{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:16px 0}
.pop{animation:pop .4s ease-out both}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
.badge{width:260px;height:auto;border-radius:24px;overflow:hidden}.badge img{display:block;width:100%;height:auto}
</style>
</head>
<body>
<nav>
<button data-v="home">Hello</button>
<button data-v="studies">Studies</button>
<button data-v="certs">Certificates</button>
<button data-v="admin">Public management</button>
<button data-v="world">International relations</button>
<button data-v="data">Data science</button>
<button data-v="next">What’s next</button>
</nav>
<main>
<section class="view" id="home">
<button class="badge" aria-label="Photo of Mbuso Mahlangu"><img alt="Mbuso Mahlangu" src="photo.jpg"></button>
<h1>Mbuso Mahlangu</h1>
<p>University of Pretoria graduate. A goal-driven self-starter and communicator with an interest in public management, international relations and data.</p>
<p><b>Languages:</b> English (advanced), Zulu (intermediate), Afrikaans (beginner)</p>
</section>
<section class="view" id="studies">
<h2>Studies</h2>
<p>Tap the certificate to flip it.</p>
<button class="flip" aria-pressed="false"><span class="inner">
<span class="face"><b>Bachelor of Administration</b><br>University of Pretoria<br>2022–2025</span>
<span class="face back">Specialising in<br><b>Public Management and International Relations</b></span>
</span></button>
<p><b>National Senior Certificate</b><br>Springs Boys High, 2020</p>
</section>
<section class="view" id="certs">
<h2>Certificates</h2>
<div class="acc">
<details><summary>TEFL Universal, 120 hours</summary><p>Teaching English as a Foreign Language.</p></details>
<details><summary>Google Analytics Certification</summary><p>Issued 15 March 2026, valid to 17 March 2027.</p></details>
<details><summary>Goldman Sachs Risk job simulation (Forage)</summary><p>Completed 4 April 2026. Covered risk assessment, credit risk analysis using financial data, and quantitative analysis of real estate scenarios.</p></details>
</div>
</section>
<section class="view" id="admin">
<h2>Public management</h2>
<div class="acc">
<details><summary>Strategic planning</summary><p>Setting goals and mapping how to reach them.</p></details>
<details><summary>Legislative interpretation</summary><p>Reading laws and working out what they require.</p></details>
<details><summary>Policy analysis</summary><p>Looking at a problem, comparing options and weighing their effects.</p></details>
<details><summary>Governance and ethics</summary><p>Understanding accountability and how public institutions should operate.</p></details>
<details><summary>Public finance basics</summary><p>How public money is budgeted, spent and checked.</p></details>
<details><summary>Research and report writing</summary><p>Gathering evidence and explaining it clearly.</p></details>
<details><summary>Project management</summary><p>Breaking a goal into tasks, timelines and responsibilities.</p></details>
</div>
</section>
<section class="view" id="world">
<h2>International relations</h2>
<div class="orbit"><div class="ring"></div>
<button data-n="Understanding how states negotiate and pursue their interests.">Diplomacy</button>
<button data-n="Reading political events and the forces behind them.">Political analysis</button>
<button data-n="Knowing the roles of bodies such as the UN, AU and SADC.">Global bodies</button>
<button data-n="Communicating respectfully across cultures.">Cross-cultural skills</button>
</div>
<p class="note" id="note" aria-live="polite">Tap a circle.</p>
</section>
<section class="view" id="data">
<h2>Data science</h2>
<p>Run a skill.</p>
<div class="row">
<button data-c="MS Office|Work with Word, Excel and PowerPoint.">MS Office</button>
<button data-c="Quantitative research|Collect and analyse numerical data.">Quantitative research</button>
<button data-c="Python|Write basic scripts to clean and explore data.">Python</button>
<button data-c="SQL|Ask a database for the records you need.">SQL</button>
<button data-c="Visualisation|Turn figures into clear charts.">Visualisation</button>
<button data-c="Statistics|Describe data with averages, spread and trends.">Statistics</button>
</div>
<div class="term" id="term" aria-live="polite">&gt; waiting for a skill…</div>
</section>
<section class="view" id="next">
<h2>What’s next</h2>
<p>I am looking for my first opportunity. Pick one.</p>
<div class="row"><button data-o="I want to learn how public service works from the inside.">Internship</button><button data-o="I want to grow my degree into a career.">Graduate programme</button><button data-o="I am ready to start, learn and contribute.">Entry-level job</button></div>
<p class="note" id="goal" aria-live="polite"></p>
<h2>Contact me</h2>
<p><a style="color:inherit" href="mailto:mbusomahlangu768@gmail.com">mbusomahlangu768@gmail.com</a><br><a style="color:inherit" href="tel:+27634268163">063 426 8163</a><br><a style="color:inherit" href="tel:+27733754339">073 375 4339</a></p>
<p>References available on request.</p>
</section>
</main>
<script>
const $=s=>document.querySelectorAll(s);
function replay(el,c){el.classList.remove(c);void el.offsetWidth;el.classList.add(c)}
function show(){
 const id=document.getElementById(location.hash.slice(1))?location.hash.slice(1):'home';
 $('.view').forEach(v=>v.classList.toggle('on',v.id===id));
 $('nav button').forEach(b=>b.setAttribute('aria-pressed',b.dataset.v===id));
}
$('nav button').forEach(b=>b.onclick=()=>{location.hash=b.dataset.v;show()});
onhashchange=show;show();
const badge=document.querySelector('.badge');badge.onclick=()=>replay(badge,'spin');
const flip=document.querySelector('.flip');flip.onclick=()=>flip.setAttribute('aria-pressed',flip.getAttribute('aria-pressed')!=='true');
function say(id,text){const e=document.getElementById(id);e.textContent=text;replay(e,'pop')}
$('[data-n]').forEach(b=>b.onclick=()=>say('note',b.dataset.n));
$('[data-o]').forEach(b=>b.onclick=()=>say('goal',b.dataset.o));
let timer;
$('[data-c]').forEach(b=>b.onclick=()=>{
 const [n,d]=b.dataset.c.split('|'),text='> run '+n+'\n'+d,t=document.getElementById('term');
 let i=0;clearInterval(timer);t.style.whiteSpace='pre-wrap';
 timer=setInterval(()=>{t.textContent=text.slice(0,++i);if(i>=text.length)clearInterval(timer)},22);
});
</script>
</body>
</html>
