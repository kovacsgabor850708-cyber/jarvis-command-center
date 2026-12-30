# jarvis-command-center
My personal JARVIS AI Command Center – futuristic digital assistant.

<!DOCTYPE html>
<html lang="hu">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#050c16">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="JARVIS">
<title>J.A.R.V.I.S. Command Center</title>

<style>
:root {
 --bg:#050b14;
 --panel:#0b1c2b;
 --panel2:#10283a;
 --cyan:#40d9ff;
 --blue:#0879b8;
 --muted:#89a9bb;
 --white:#e5f8ff;
 --green:#49e6a8;
 --red:#ff647c;
 --line:#17465d;
}
* {box-sizing:border-box}
body {
 margin:0;
 background:
 radial-gradient(ellipse at 50% 0%,#123b55 0%,transparent 48%),
 var(--bg);
 color:var(--white);
 font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
 min-height:100vh;
 padding-bottom:90px;
}
header {
 padding:22px 18px 15px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 border-bottom:1px solid var(--line);
}
.brand {
 font-size:25px;
 letter-spacing:4px;
 color:var(--cyan);
 font-weight:800;
 text-shadow:0 0 15px #40d9ff66;
}
.subtitle {
 font-size:9px;
 letter-spacing:2px;
 color:var(--muted);
 margin-top:5px;
}
.online {
 font-size:10px;
 color:var(--green);
 border:1px solid #246c58;
 padding:7px 10px;
 border-radius:20px;
}
main {
 max-width:760px;
 margin:auto;
 padding:16px 14px;
}
.page {display:none}
.page.active {display:block}
.hero {
 text-align:center;
 padding:22px 0;
}
.core {
 width:125px;
 height:125px;
 margin:auto;
 border:1px solid var(--cyan);
 border-radius:50%;
 display:grid;
 place-items:center;
 position:relative;
 box-shadow:0 0 22px #159ccc66,inset 0 0 25px #159ccc44;
 animation:pulse 3s infinite;
}
.core:before,.core:after {
 content:"";
 position:absolute;
 border:1px solid #168fc4;
 border-radius:50%;
 inset:-9px;
 animation:rotate 12s linear infinite;
}
.core:after {
 inset:9px;
 border-style:dashed;
 animation:rotate 8s linear infinite reverse;
}
.core span {
 font-size:44px;
 color:var(--cyan);
 text-shadow:0 0 20px var(--cyan);
}
@keyframes pulse {
 50% {box-shadow:0 0 38px #159cccaa,inset 0 0 35px #159ccc66}
}
@keyframes rotate {to {transform:rotate(360deg)}}
h1 {
 font-size:18px;
 letter-spacing:4px;
 color:var(--cyan);
 margin:18px 0 6px;
}
.muted {color:var(--muted);font-size:12px}
.grid {
 display:grid;
 grid-template-columns:repeat(2,minmax(0,1fr));
 gap:10px;
}
.panel {
 background:linear-gradient(145deg,var(--panel2),var(--panel));
 border:1px solid var(--line);
 border-radius:13px;
 padding:15px;
 box-shadow:0 8px 25px #0003;
}
.panel h3 {
 font-size:11px;
 letter-spacing:1.5px;
 color:var(--cyan);
 margin:0 0 12px;
}
.value {font-size:17px;font-weight:700}
.small {font-size:11px;color:var(--muted);margin-top:5px}
.section {margin-top:13px}
button,input,textarea {font:inherit}
button {
 background:#10354c;
 border:1px solid #23769a;
 color:var(--white);
 border-radius:9px;
 padding:11px 13px;
 cursor:pointer;
}
button:active {background:#17628a}
.primary {background:#07517a;border-color:var(--cyan)}
.full {width:100%}
input,textarea {
 width:100%;
 background:#061321;
 border:1px solid var(--line);
 border-radius:8px;
 color:var(--white);
 padding:12px;
 outline:none;
}
textarea {min-height:110px;resize:vertical}
.row {display:flex;gap:8px;margin-top:9px}
.row input {min-width:0}
.row button {white-space:nowrap}
nav {
 position:fixed;
 bottom:0;
 left:0;
 right:0;
 z-index:10;
 display:grid;
 grid-template-columns:repeat(6,1fr);
 background:#071421f2;
 border-top:1px solid var(--line);
 padding:9px 2px max(9px,env(safe-area-inset-bottom));
 backdrop-filter:blur(14px);
}
nav button {
 border:0;
 background:transparent;
 padding:7px 1px;
 color:var(--muted);
 font-size:9px;
}
nav button.active {color:var(--cyan)}
nav span {display:block;font-size:19px;margin-bottom:4px}
.task {
 display:flex;
 align-items:center;
 gap:9px;
 padding:11px 0;
 border-bottom:1px solid #173246;
 font-size:13px;
}
.task input {width:19px;height:19px;accent-color:#26c6f5}
.task.done span {text-decoration:line-through;color:#718b9b}
.memory-item {
 border-bottom:1px solid #173246;
 padding:12px 0;
 overflow-wrap:anywhere;
}
.memory-item p {white-space:pre-wrap;font-size:13px;line-height:1.5}
.memory-item button {padding:6px 10px;font-size:11px}
.statusline {
 display:flex;
 justify-content:space-between;
 gap:8px;
 padding:11px 0;
 border-bottom:1px solid #173246;
 font-size:12px;
}
.statusline b {color:var(--green);font-weight:500;text-align:right}
footer {
 text-align:center;
 color:#64879b;
 font-size:9px;
 padding:22px;
}
@media(min-width:600px) {
 .grid {grid-template-columns:repeat(3,1fr)}
}
</style>
</head>

<body>

<header>
 <div>
  <div class="brand">J.A.R.V.I.S.</div>
  <div class="subtitle">PERSONAL INTELLIGENCE SYSTEM</div>
 </div>
 <div class="online">● ONLINE</div>
</header>

<main>

<!-- HOME -->
<section id="home" class="page active">
 <div class="hero">
  <div class="core"><span>◉</span></div>
  <h1>COMMAND CENTER</h1>
  <div class="muted">JUST A RATHER VERY INTELLIGENT SYSTEM</div>
 </div>

 <div class="grid">
  <div class="panel">
   <h3>◷ SYSTEM TIME</h3>
   <div class="value" id="clock">--:--:--</div>
   <div class="small" id="date">Betöltés...</div>
  </div>
  <div class="panel">
   <h3>▣ AI CORE</h3>
   <div class="value">READY</div>
   <div class="small">ChatGPT indításra kész</div>
  </div>
  <div class="panel">
   <h3>▤ MEMORY BANK</h3>
   <div class="value" id="memoryCount">0</div>
   <div class="small">Mentett jegyzet</div>
  </div>
  <div class="panel">
   <h3>✓ DAILY TASKS</h3>
   <div class="value" id="taskCount">0 / 0</div>
   <div class="small">Elvégzett feladat</div>
  </div>
  <div class="panel">
   <h3>⌁ DEVICE</h3>
   <div class="value">iPhone 14</div>
   <div class="small">Mobil vezérlőközpont</div>
  </div>
  <div class="panel">
   <h3>◈ INTERFACE</h3>
   <div class="value">VERSION 1.0</div>
   <div class="small">Holographic mode</div>
  </div>
 </div>

 <div class="panel section">
  <h3>QUICK ACCESS</h3>
  <button class="primary full" onclick="openAI()">✧ JARVIS AI MEGNYITÁSA</button>
  <div class="row">
   <button class="full" onclick="showPage('memory')">Memória</button>
   <button class="full" onclick="showPage('tasks')">Feladatok</button>
  </div>
 </div>
</section>

<!-- AI CENTER -->
<section id="chat" class="page">
 <div class="panel">
  <h3>AI COMMUNICATION CENTER</h3>
  <div class="core" style="width:85px;height:85px">
   <span style="font-size:29px">◉</span>
  </div>
  <h2 style="color:var(--cyan);font-size:18px">JARVIS AI</h2>
  <p class="muted">A mesterséges intelligencia a ChatGPT alkalmazáson keresztül érhető el.</p>
  <button class="primary full" onclick="openAI()">CHATGPT INDÍTÁSA ↗</button>
 </div>

 <div class="panel section">
  <h3>JARVIS PERSONALITY</h3>
  <p class="muted">Ezt az üzenetet másold be új ChatGPT-beszélgetésbe, ha aktiválni szeretnéd a JARVIS személyiséget.</p>
  <textarea id="prompt">Te vagy J.A.R.V.I.S., a személyes digitális asszisztensem. Magyarul kommunikálj. Legyél intelligens, higgadt, udvarias, precíz és enyhén humoros. Szólíts Uramnak, ha természetes. Segíts tervezni, rendszerezni és megoldani a feladataimat. Légy őszinte a képességeidről. Ne állítsd, hogy elvégeztél valamit, ha valójában nem történt meg.</textarea>
  <button class="full section" onclick="copyPrompt()">ÜZENET MÁSOLÁSA</button>
 </div>
</section>

<!-- MEMORY -->
<section id="memory" class="page">
 <div class="panel">
  <h3>▤ DIGITAL MEMORY BANK</h3>
  <p class="muted">Fontos információk és projektjegyzetek mentése.</p>
  <textarea id="memoryInput" placeholder="Mit szeretnél, hogy a JARVIS megőrizzen?"></textarea>
  <button class="primary full section" onclick="saveMemory()">MEMÓRIA MENTÉSE</button>
  <div class="small" id="memoryMessage"></div>
 </div>
 <div class="panel section">
  <h3>STORED MEMORY</h3>
  <div id="memoryList" class="muted">Még nincs mentett jegyzet.</div>
  <button class="full section" onclick="clearMemory()">ÖSSZES MEMÓRIA TÖRLÉSE</button>
 </div>
</section>

<!-- DAILY TASKS -->
<section id="tasks" class="page">
 <div class="panel">
  <h3>◷ DAILY ASSISTANT</h3>
  <div class="muted" id="taskDate"></div>
  <div class="row">
   <input id="taskInput" placeholder="Új feladat hozzáadása...">
   <button class="primary" onclick="addTask()">HOZZÁAD</button>
  </div>
  <div id="taskList" class="section"></div>
  <div class="small" id="taskMessage"></div>
 </div>
</section>

<!-- SYSTEM STATUS -->
<section id="status" class="page">
 <div class="panel">
  <h3>◈ SYSTEM DIAGNOSTICS</h3>
  <div class="statusline"><span>Vezérlőfelület</span><b>AKTÍV</b></div>
  <div class="statusline"><span>Helyi memória</span><b id="storageStatus">ELLENŐRZÉS</b></div>
  <div class="statusline"><span>Internetkapcsolat</span><b id="networkStatus">ELLENŐRZÉS</b></div>
  <div class="statusline"><span>AI API kapcsolat</span><b>NINCS BEÁLLÍTVA</b></div>
  <div class="statusline"><span>Automatizálás</span><b>ALAP VERZIÓ</b></div>
  <p class="small">Az állapotjelzések a webalkalmazás működését mutatják, nem az iPhone teljes rendszerdiagnosztikáját.</p>
 </div>

 <div class="panel section">
  <h3>DEVICE INFORMATION</h3>
  <div class="statusline"><span>Böngésző</span><b id="browser">Web</b></div>
  <div class="statusline"><span>Képernyő</span><b id="screenSize">--</b></div>
  <div class="statusline"><span>Verzió</span><b>JARVIS 1.0</b></div>
 </div>
</section>

<!-- QUICK COMMANDS -->
<section id="shortcuts" class="page">
 <div class="panel">
  <h3>⌘ QUICK COMMANDS</h3>
  <button class="primary full" onclick="openAI()">ChatGPT megnyitása ↗</button>
  <button class="full section" onclick="showPage('memory')">Digitális memória</button>
  <button class="full section" onclick="showPage('tasks')">Napi feladatok</button>
  <button class="full section" onclick="showPage('status')">Rendszerdiagnosztika</button>
  <button class="full section" onclick="window.location.href='mailto:'">E-mail indítása</button>
  <button class="full section" onclick="window.open('https://www.google.com','_blank')">Google keresés ↗</button>
 </div>
</section>

</main>

<nav>
 <button class="active" data-page="home" onclick="showPage('home')"><span>⌂</span>Főoldal</button>
 <button data-page="chat" onclick="showPage('chat')"><span>✧</span>AI</button>
 <button data-page="memory" onclick="showPage('memory')"><span>▤</span>Memória</button>
 <button data-page="tasks" onclick="showPage('tasks')"><span>✓</span>Feladatok</button>
 <button data-page="status" onclick="showPage('status')"><span>◈</span>Rendszer</button>
 <button data-page="shortcuts" onclick="showPage('shortcuts')"><span>⌘</span>Parancsok</button>
</nav>

<footer>
 J.A.R.V.I.S. COMMAND CENTER · VERSION 1.0<br>
 PERSONAL INTELLIGENCE INTERFACE
</footer>

<script>
const $ = id => document.getElementById(id);

function getData(key,fallback) {
 try {
  const value=localStorage.getItem(key);
  return value===null ? fallback : JSON.parse(value);
 } catch(e) {return fallback;}
}

function saveData(key,value) {
 try {
  localStorage.setItem(key,JSON.stringify(value));
  return true;
 } catch(e) {return false;}
}

function showPage(id) {
 document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
 document.querySelectorAll('nav button').forEach(b=>b.classList.remove('active'));
 $(id).classList.add('active');
 const button=document.querySelector('[data-page="'+id+'"]');
 if(button) button.classList.add('active');
 window.scrollTo(0,0);
 if(id==='status') updateStatus();
}

function openAI() {
 window.location.href='https://chatgpt.com/';
}

/* CLOCK */
function updateClock() {
 const now=new Date();
 $('clock').textContent=now.toLocaleTimeString('hu-HU');
 $('date').textContent=now.toLocaleDateString('hu-HU',{
  year:'numeric',month:'long',day:'numeric'
 });
 $('taskDate').textContent=now.toLocaleDateString('hu-HU',{
  weekday:'long',year:'numeric',month:'long',day:'numeric'
 });
}

/* MEMORY */
function saveMemory() {
 const text=$('memoryInput').value.trim();
 if(!text) {
  $('memoryMessage').textContent='Előbb írj be egy jegyzetet.';
  return;
 }
 const memories=getData('jarvis_memories',[]);
 memories.push({id:Date.now(),text});
 if(saveData('jarvis_memories',memories)) {
  $('memoryInput').value='';
  renderMemory();
  $('memoryMessage').textContent='Jegyzet sikeresen elmentve.';
 } else {
  $('memoryMessage').textContent='A mentés nem sikerült. Ellenőrizd a böngésző tárhelyét.';
 }
}

function deleteMemory(id) {
 const memories=getData('jarvis_memories',[]);
 const updated=memories.filter(m=>m.id!==id);
 if(saveData('jarvis_memories',updated)) renderMemory();
}

function clearMemory() {
 if(!confirm('Biztosan törlöd az összes mentett jegyzetet?')) return;
 localStorage.removeItem('jarvis_memories');
 renderMemory();
}

function renderMemory() {
 const memories=getData('jarvis_memories',[]);
 $('memoryCount').textContent=memories.length;
 const list=$('memoryList');
 list.innerHTML='';

 if(!memories.length) {
  list.textContent='Még nincs mentett jegyzet.';
  return;
 }

 memories.slice().reverse().forEach(m=>{
  const item=document.createElement('div');
  item.className='memory-item';
  const p=document.createElement('p');
  p.textContent=m.text;
  const del=document.createElement('button');
  del.textContent='TÖRLÉS';
  del.addEventListener('click',()=>deleteMemory(m.id));
  item.append(p,del);
  list.append(item);
 });
}

/* TASKS */
function addTask() {
 const input=$('taskInput');
 const name=input.value.trim();
 if(!name) return;

 const tasks=getData('jarvis_tasks',[]);
 tasks.push({id:Date.now(),name,done:false});

 if(saveData('jarvis_tasks',tasks)) {
  input.value='';
  renderTasks();
 } else {
  $('taskMessage').textContent='A feladat mentése nem sikerült.';
 }
}

function toggleTask(id) {
 const tasks=getData('jarvis_tasks',[]);
 const task=tasks.find(t=>t.id===id);
 if(!task) return;
 task.done=!task.done;
 saveData('jarvis_tasks',tasks);
 renderTasks();
}

function deleteTask(id) {
 const tasks=getData('jarvis_tasks',[]);
 saveData('jarvis_tasks',tasks.filter(t=>t.id!==id));
 renderTasks();
}

function renderTasks() {
 const tasks=getData('jarvis_tasks',[]);
 const list=$('taskList');
 list.innerHTML='';

 tasks.forEach(task=>{
  const row=document.createElement('div');
  row.className='task'+(task.done?' done':'');

  const checkbox=document.createElement('input');
  checkbox.type='checkbox';
  checkbox.checked=task.done;
  checkbox.addEventListener('change',()=>toggleTask(task.id));

  const label=document.createElement('span');
  label.textContent=task.name;
  label.style.flex='1';

  const del=document.createElement('button');
  del.textContent='×';
  del.setAttribute('aria-label','Feladat törlése');
  del.addEventListener('click',()=>deleteTask(task.id));

  row.append(checkbox,label,del);
  list.append(row);
 });

 const done=tasks.filter(t=>t.done).length;
 $('taskCount').textContent=done+' / '+tasks.length;
 $('taskMessage').textContent=tasks.length
  ? 'A feladatok helyben mentve vannak.'
  : 'Még nincs hozzáadott feladat.';
}

/* COPY */
async function copyPrompt() {
 try {
  await navigator.clipboard.writeText($('prompt').value);
  alert('JARVIS személyisége másolva!');
 } catch(e) {
  $('prompt').select();
  alert('Jelöld ki és másold ki a szöveget.');
 }
}

/* SYSTEM */
function updateStatus() {
 try {
  localStorage.setItem('jarvis_test','ok');
  localStorage.removeItem('jarvis_test');
  $('storageStatus').textContent='MŰKÖDIK';
 } catch(e) {
  $('storageStatus').textContent='NEM ELÉRHETŐ';
 }

 $('networkStatus').textContent=navigator.onLine?'KAPCSOLAT':'OFFLINE';
 $('browser').textContent=navigator.userAgent.includes('Safari')?'Safari':'Mobil böngésző';
 $('screenSize').textContent=screen.width+' × '+screen.height;
}

window.addEventListener('online',updateStatus);
window.addEventListener('offline',updateStatus);

updateClock();
setInterval(updateClock,1000);
renderMemory();
renderTasks();
updateStatus();
</script>

</body>
</html>
