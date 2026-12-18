<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Prompt Vault 3D</title>
<style>
:root{--bg:#080b16;--panel:#11182b;--panel2:#17213a;--line:#263451;--text:#f3f6ff;--muted:#9ba9c5;--cyan:#55e6ff;--purple:#a78bfa;--pink:#ff72c6}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 75% 5%,#22205a 0,transparent 35%),radial-gradient(ellipse at 5% 70%,#073b50 0,transparent 32%),var(--bg);color:var(--text);font-family:Inter,Segoe UI,Arial,sans-serif;min-height:100vh}
header{display:flex;justify-content:space-between;align-items:center;padding:22px clamp(18px,5vw,70px);border-bottom:1px solid #ffffff12;position:sticky;top:0;background:#080b16d9;backdrop-filter:blur(18px);z-index:5}
.brand{display:flex;gap:12px;align-items:center;font-weight:800;font-size:19px;letter-spacing:.3px}.logo{width:40px;height:40px;border-radius:13px;background:linear-gradient(135deg,var(--cyan),var(--purple));display:grid;place-items:center;color:#08101d;font-size:22px;box-shadow:0 0 28px #55e6ff55}
.status{font-size:12px;color:var(--muted);display:flex;align-items:center;gap:8px}.dot{width:8px;height:8px;border-radius:50%;background:#ffbd59}.dot.online{background:#55e6a5;box-shadow:0 0 10px #55e6a5}
main{max-width:1200px;margin:auto;padding:34px 22px 70px}
.top-ad-slot{display:flex;justify-content:flex-start;align-items:center;margin-bottom:18px;min-height:54px;overflow-x:auto}
.ad-box-300{display:flex;justify-content:center;align-items:center;margin:24px 0;min-height:254px}
.ad-box-300 iframe{border:0;width:300px;height:250px;max-width:100%;border-radius:12px;background:transparent}
.hero{display:grid;grid-template-columns:1.2fr .8fr;gap:25px;align-items:center;min-height:300px}
.eyebrow{color:var(--cyan);font-size:12px;letter-spacing:3px;text-transform:uppercase;font-weight:800}.hero h1{font-size:clamp(36px,5vw,62px);line-height:1.02;margin:13px 0}.hero h1 span{background:linear-gradient(90deg,var(--cyan),var(--purple),var(--pink));-webkit-background-clip:text;color:transparent}.hero p{color:var(--muted);line-height:1.7;max-width:590px}
.scene{height:270px;display:grid;place-items:center;perspective:800px;overflow:hidden}.cube{width:135px;height:135px;position:relative;transform-style:preserve-3d;animation:spin 14s infinite linear}.cube div{position:absolute;width:135px;height:135px;border:1px solid #a9efff99;background:linear-gradient(135deg,#55e6ff44,#a78bfa44);box-shadow:inset 0 0 35px #55e6ff25,0 0 25px #a78bfa25;display:grid;place-items:center;font-size:42px;color:#d9faff;backdrop-filter:blur(3px)}.front{transform:translateZ(67.5px)}.back{transform:rotateY(180deg) translateZ(67.5px)}.right{transform:rotateY(90deg) translateZ(67.5px)}.left{transform:rotateY(-90deg) translateZ(67.5px)}.top{transform:rotateX(90deg) translateZ(67.5px)}.bottom{transform:rotateX(-90deg) translateZ(67.5px)}@keyframes spin{to{transform:rotateX(360deg) rotateY(360deg)}}
.toolbar{display:flex;gap:12px;align-items:center;margin:20px 0 24px;flex-wrap:wrap}.search{flex:1;min-width:210px;background:#11182b;border:1px solid var(--line);border-radius:14px;padding:14px 16px;color:white;outline:none}.search:focus{border-color:var(--cyan);box-shadow:0 0 0 3px #55e6ff18}.count{color:var(--muted);font-size:13px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:17px}.card{background:linear-gradient(145deg,#17213aee,#0f1526ee);border:1px solid #ffffff16;border-radius:19px;padding:18px;box-shadow:0 15px 35px #0003;transition:.25s;position:relative;overflow:hidden}.card:hover{transform:translateY(-5px);border-color:#55e6ff77;box-shadow:0 18px 45px #0006,0 0 25px #55e6ff12}.card:before{content:"";position:absolute;inset:0 0 auto;height:2px;background:linear-gradient(90deg,var(--cyan),var(--purple),var(--pink))}
.cardtop{display:flex;justify-content:space-between;align-items:center;gap:10px}.tag{font-size:10px;color:var(--cyan);background:#55e6ff12;border:1px solid #55e6ff33;border-radius:20px;padding:6px 9px;text-transform:uppercase;letter-spacing:1px}.number{color:#647493;font-size:12px}.preview{color:#c2cce0;font-size:13px;line-height:1.6;margin:16px 0;white-space:pre-wrap;display:-webkit-box;-webkit-line-clamp:4;-webkit-box-orient:vertical;overflow:hidden;min-height:82px}.promptname{font-weight:800;font-size:16px;color:#fff;margin:8px 0 14px;overflow-wrap:anywhere}
.actions{display:flex;gap:8px}.btn{border:1px solid var(--line);background:#202b46;color:#eaf2ff;border-radius:10px;padding:10px 13px;cursor:pointer;font-weight:700;font-size:12px;transition:.2s}.btn:hover{border-color:var(--cyan);color:var(--cyan)}.btn.primary{background:linear-gradient(100deg,#55dff2,#9a83ff);border:0;color:#08101c}.btn.copy{margin-left:auto}
.empty{grid-column:1/-1;text-align:center;padding:45px;color:var(--muted);border:1px dashed var(--line);border-radius:18px}
footer{text-align:center;color:#6f7d99;font-size:12px;padding:25px}
.modal{display:none;position:fixed;inset:0;background:#030611d9;backdrop-filter:blur(10px);z-index:10;padding:18px;align-items:center;justify-content:center}.modal.show{display:flex}.dialog{width:min(760px,100%);max-height:85vh;overflow:auto;background:#111a2e;border:1px solid #526184;border-radius:20px;padding:23px;box-shadow:0 25px 80px #0009}.dialoghead{display:flex;justify-content:space-between;align-items:center;gap:15px}.dialog h2{margin:0;font-size:21px}.close{background:none;border:0;color:white;font-size:25px;cursor:pointer}.fullprompt{white-space:pre-wrap;overflow-wrap:anywhere;background:#080e1d;border:1px solid #263451;padding:18px;border-radius:13px;color:#e1eaff;line-height:1.7;font-size:14px;margin:18px 0}
.notice{color:#9ba9c5;font-size:12px;margin-top:15px;line-height:1.6}
@media(max-width:720px){header{padding:15px 18px}.hero{grid-template-columns:1fr}.scene{height:190px}.hero h1{font-size:42px}.toolbar{margin-top:5px}}
</style>
<!-- Code 2 -->
<script data-cfasync="false" src="https://bauval.org/14/23b35e6a6010d51eeae5e5a8f3db8ae8"></script>
</head>
<body>
<header><div class="brand"><div class="logo">✦</div> MY PROMPT VAULT</div><div class="status"><span class="dot" id="statusDot"></span><span id="statusText">Connecting to Firebase…</span></div></header>
<main>
<!-- Code 3: Top-left above hero English heading -->
<div class="top-ad-slot" aria-label="Top Banner Ad">
<script>
  atOptions = {
    'key' : '4fc029189fb68e31c442cd10fe5bfbbf',
    'format' : 'iframe',
    'height' : 50,
    'width' : 320,
    'params' : {}
  };
</script>
<script data-cfasync="false" src="https://bauval.org/22/4fc029189fb68e31c442cd10fe5bfbbf"></script>
</div>

<section class="hero"><div><div class="eyebrow">Your personal prompt library</div><h1>Keep ideas.<br><span>Create anything.</span></h1><p>Your prompts, neatly stored in one place. Open any prompt to read it fully, then copy it with one click. Prompts are loaded from your Firebase Realtime Database.</p></div><div class="scene"><div class="cube"><div class="front">✦</div><div class="back">✧</div><div class="right">⌘</div><div class="left">✺</div><div class="top">◇</div><div class="bottom">✧</div></div></div></section>
<div class="toolbar"><input class="search" id="search" placeholder="Search prompt name or content…"><span class="count" id="count">Loading prompts…</span></div>
<section class="grid" id="promptGrid"><div class="empty">Connecting to your prompt collection…</div></section>

<!-- Code 1: Native container below prompt grid -->
<div class="notice">
<script async fetchpriority="high" data-cfasync="false" src="https://bauval.org/21/447256b54c3472ffa27229dd4b98fa55"></script>
<div id="container-447256b54c3472ffa27229dd4b98fa55"></div>
</div>

<!-- Code 4: 300x250 banner in isolated iframe -->
<div class="ad-box-300" aria-label="Sidebar/Bottom Banner Ad">
<iframe title="Ad Slot 300x250" scrolling="no" srcdoc="<!DOCTYPE html><html><head><style>body{margin:0;display:flex;justify-content:center;align-items:center;background:transparent;}</style></head><body><script>atOptions={'key':'1006cfc036f7e32b4bdeff22fa8eb7d4','format':'iframe','height':250,'width':300,'params':{}};</script><script data-cfasync='false' src='https://bauval.org/22/1006cfc036f7e32b4bdeff22fa8eb7d4'></script></body></html>"></iframe>
</div>

<div class="notice">This website displays prompts saved under the <b>prompts</b> path in your Firebase Realtime Database. Add or update prompts by importing your JSON file in Firebase Console.</div>
</main>
<footer>MY PROMPT VAULT · Built for your ideas</footer>
<div class="modal" id="modal"><div class="dialog"><div class="dialoghead"><h2 id="modalTitle">Prompt</h2><button class="close" id="closeModal" aria-label="Close">×</button></div><div class="fullprompt" id="modalPrompt"></div><div class="actions"><button class="btn primary" id="modalCopy">⧉ Copy Prompt</button><button class="btn" id="modalClose2">Close</button></div></div></div>
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-app.js";
import { getDatabase, ref, onValue } from "https://www.gstatic.com/firebasejs/13.3.0/firebase-database.js";

const firebaseConfig = {
apiKey: "AIzaSyA5UBOyqBHuavokdChNj6VVbQp9WE08BtA",
authDomain: "sign-up-4fcb6.firebaseapp.com",
databaseURL: "https://sign-up-4fcb6-default-rtdb.firebaseio.com",
projectId: "sign-up-4fcb6",
storageBucket: "sign-up-4fcb6.firebasestorage.app",
messagingSenderId: "923679737440",
appId: "1:923679737440:web:a5a71550707c18a5d16505"
};

const app = initializeApp(firebaseConfig);
const db = getDatabase(app);
const grid = document.getElementById("promptGrid");
const search = document.getElementById("search");
const count = document.getElementById("count");
const modal = document.getElementById("modal");
let prompts = [];
let activePrompt = "";

function normalize(data) {
if (!data) return [];
const list = Array.isArray(data) ? data : Object.entries(data).map(([id,p]) => ({id,...p}));
return list.filter(p => p && (p.name || p.title) && (p.prompt || p.content))
.map((p,i) => ({id:p.id || String(i+1), name:p.name || p.title, prompt:p.prompt || p.content, category:p.category || "My Prompts"}));
}

function render() {
const term = search.value.trim().toLowerCase();
const shown = prompts.filter(p => p.name.toLowerCase().includes(term) || p.prompt.toLowerCase().includes(term) || p.category.toLowerCase().includes(term));
count.textContent = `${shown.length} prompt${shown.length===1?"":"s"}`;
grid.innerHTML = "";
if (!shown.length) { grid.innerHTML = '<div class="empty">No prompts found. Import your prompts.json file into Firebase.</div>'; return; }
shown.forEach((p,i) => {
const card = document.createElement("article"); card.className="card";
const top=document.createElement("div");top.className="cardtop";
const tag=document.createElement("span");tag.className="tag";tag.textContent=p.category;
const num=document.createElement("span");num.className="number";num.textContent=`PROMPT ${(i+1).toString().padStart(2,"0")}`;
top.append(tag,num);
const preview=document.createElement("div");preview.className="preview";preview.textContent=p.prompt;
const name=document.createElement("div");name.className="promptname";name.textContent=p.name;
const actions=document.createElement("div");actions.className="actions";
const open=document.createElement("button");open.className="btn";open.textContent="Open Prompt";open.addEventListener("click",()=>openPrompt(p));
const copy=document.createElement("button");copy.className="btn primary copy";copy.textContent="⧉ Copy";copy.addEventListener("click",()=>copyPrompt(p.prompt,copy));
actions.append(open,copy);card.append(top,preview,name,actions);grid.append(card);
});
}

function openPrompt(p) {
activePrompt=p.prompt;document.getElementById("modalTitle").textContent=p.name;
document.getElementById("modalPrompt").textContent=p.prompt;modal.classList.add("show");
}

async function copyPrompt(value,button) {
try { await navigator.clipboard.writeText(value); const old=button.textContent;button.textContent="✓ Copied";setTimeout(()=>button.textContent=old,1400); }
catch { const area=document.createElement("textarea");area.value=value;document.body.append(area);area.select();document.execCommand("copy");area.remove();button.textContent="✓ Copied";setTimeout(()=>button.textContent="⧉ Copy",1400); }
}

document.getElementById("modalCopy").addEventListener("click",e=>copyPrompt(activePrompt,e.currentTarget));
function closeModal(){modal.classList.remove("show")}
document.getElementById("closeModal").addEventListener("click",closeModal);
document.getElementById("modalClose2").addEventListener("click",closeModal);
modal.addEventListener("click",e=>{if(e.target===modal)closeModal()});
search.addEventListener("input",render);

onValue(ref(db,"prompts"), snapshot => {
prompts=normalize(snapshot.val());render();
document.getElementById("statusDot").classList.add("online");
document.getElementById("statusText").textContent="Firebase connected";
}, error => {
grid.innerHTML='<div class="empty">Could not load prompts. Check your Firebase Realtime Database rules and the prompts path.</div>';
count.textContent="Connection error";
document.getElementById("statusText").textContent="Firebase connection error";
console.error(error);
});
</script>
</body>
</html>
