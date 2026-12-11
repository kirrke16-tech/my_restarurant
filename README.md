 <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
  firebase.initializeApp({ /* your config from Firebase */ });
  const db = firebase.firestore();
</script>
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Spice Garden</title>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&family=Sora:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<style>
*{box-sizing:border-box}[hidden],.hide{display:none!important}body{margin:0}
/* ---------- OWNER ---------- */
body.O{--bg:#EEF2F1;--card:#fff;--ink:#17302B;--muted:#5E716C;--line:#D4DDDA;--call:#C8412D;--new:#E8A317;--cook:#2B6CB0;--done:#2F7D4F;background:var(--bg);color:var(--ink);font-family:Sora,system-ui,sans-serif}
@media(prefers-color-scheme:dark){body.O{--bg:#0F1C19;--card:#182925;--ink:#E6EFEC;--muted:#93A6A1;--line:#2A3F3A;color-scheme:dark}}
.O header{padding:16px 20px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:8px}.O header a{color:inherit;font-size:.85rem}
.O h1{font-size:1.3rem;margin:0}.O h2{font-size:1rem;margin:0 0 10px}
.O main{padding:0 20px 40px;display:grid;gap:20px;max-width:1100px;margin:auto}
.O section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px}
.O .tables{display:grid;grid-template-columns:repeat(auto-fill,minmax(90px,1fr));gap:10px}
.O .t{border-radius:10px;padding:14px 8px;text-align:center;font-weight:700;border:2px solid var(--line)}
.O .t small{display:block;font-weight:400;font-size:.75rem;color:var(--muted);margin-top:4px}
.O .t.call{border-color:var(--call);background:color-mix(in srgb,var(--call) 15%,transparent);animation:pulse 1s infinite}.O .t.busy{border-color:var(--new)}
@keyframes pulse{50%{opacity:.6}}@media(prefers-reduced-motion:reduce){.O .t.call{animation:none}}
.O .t a{display:block;color:inherit;text-decoration:none}.O .t .qr{font-size:.72rem;font-weight:400;text-decoration:underline;margin-top:6px}.O .t button{margin-top:6px;padding:4px 8px;font-size:.72rem}
.O .row{display:flex;justify-content:space-between;align-items:center;gap:10px;padding:10px 0;border-top:1px solid var(--line);flex-wrap:wrap}.O .row:first-child{border-top:0}
.O .tag{font-size:.75rem;padding:3px 8px;border-radius:20px;color:#fff}
.O .new{background:var(--new)}.O .preparing{background:var(--cook)}.O .served{background:var(--done)}.O .paid{background:var(--muted)}.O .cancelled{background:var(--call)}
.O button{font:inherit;font-size:.85rem;border:0;border-radius:8px;padding:8px 12px;background:var(--ink);color:var(--bg);cursor:pointer}
.O button.alt{background:transparent;color:var(--ink);border:1px solid var(--line)}
.O input,.O select{font:inherit;padding:8px;border-radius:8px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
.O :focus-visible{outline:3px solid var(--new);outline-offset:2px}
.O .muted{color:var(--muted);font-size:.85rem}
.O .stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px}.O .stat{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px}.O .stat b{display:block;font-size:1.4rem;overflow-wrap:anywhere}.O .stat span{color:var(--muted);font-size:.8rem}
.O .tabs{display:flex;gap:6px;flex-wrap:wrap;margin-bottom:8px}
.O .form{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:8px;margin-bottom:10px}
.O label.chk{display:flex;gap:8px;align-items:center;margin-bottom:10px}
#banner{background:#C8412D;color:#fff;padding:12px;border-radius:10px;margin:0}
/* ---------- CUSTOMER ---------- */
body.C{--bg:#eef3ec;--card:#fff;--ink:#16241c;--mute:#5d6e63;--leaf:#1f5c3d;--gold:#e0a419;--line:#d6e0d6;--hero:#0f3d2b;--tint:#e3eee1;--chili:#c8412d;background:var(--bg);color:var(--ink);font:16px/1.45 "Bricolage Grotesque",system-ui,sans-serif;padding-bottom:132px}
@media(prefers-color-scheme:dark){body.C{--bg:#0f1712;--card:#18241c;--ink:#e7efe8;--mute:#9db0a3;--leaf:#5fbf8a;--gold:#f0bb3c;--line:#2a3a2f;--hero:#0a2a1d;--tint:#22352a;color-scheme:dark}}
.C main{max-width:560px;margin:auto;padding:0 16px}
.C .hero{background:radial-gradient(circle at 18px 18px,rgba(224,164,25,.25) 2px,transparent 2.5px) 0 0/36px 36px,var(--hero);color:#fff;padding:calc(26px + env(safe-area-inset-top,0px)) 16px 56px;border-radius:0 0 28px 28px}
.C .hero>div{max-width:560px;margin:auto}.C .hrow{display:flex;justify-content:space-between;align-items:center;gap:12px}
.C .hero h1{font-size:2.4rem;line-height:1;margin:0;font-weight:800;letter-spacing:-.02em}.C .hero p{margin:8px 0 0;color:#cfe3d6}
.C .tb{background:var(--gold);color:#16241c;border-radius:18px;padding:10px 18px;text-align:center;line-height:1;transform:rotate(3deg);box-shadow:0 6px 0 rgba(0,0,0,.2);flex:none}
.C .tb small{display:block;font-size:.75rem;font-weight:600}.C .tb b{font-size:2.1rem;font-weight:800}
.C .hbtns{display:flex;align-items:center;gap:10px;margin-top:18px;flex-wrap:wrap}.C .hero .gold{background:rgba(255,255,255,.12);color:#fff;border:1.5px solid rgba(255,255,255,.45)}.C .hero .note{color:#cfe3d6;margin:0}
.C .ann{position:relative;background:var(--gold);color:#16241c;border-radius:14px;padding:12px 14px;margin-top:-32px;font-weight:600}
.C .srch{position:relative;margin-top:-28px}.C .ann:not([hidden])~#cMenu .srch{margin-top:14px}
.C .srch input{margin:0;padding:14px 18px;border-radius:16px;border:0;background:var(--card);box-shadow:0 8px 24px rgba(15,61,43,.22)}
.C h2{font-size:1.2rem;margin:20px 0 10px}
.C .chips{display:flex;gap:8px;overflow-x:auto;padding:14px 0 6px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5;scrollbar-width:none}
.C .chip{flex:none;background:var(--card);color:var(--ink);border:1.5px solid var(--line);border-radius:999px;padding:7px 15px}.C .chip.on{background:var(--leaf);color:#fff;border-color:var(--leaf)}
.C .dish{display:flex;gap:12px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:12px;margin-bottom:10px}.C .dish.off{opacity:.55}
.C .em{flex:none;width:60px;height:60px;border-radius:16px;background:var(--tint);display:grid;place-items:center;font-size:1.9rem}
.C .di{flex:1;min-width:0}.C .di b{display:flex;align-items:center;gap:6px}.C .ds{display:block;color:var(--mute);font-size:.86rem}.C .pr{display:block;font-weight:800;color:var(--leaf)}
.C .vd{width:14px;height:14px;border:2px solid;border-radius:3px;display:inline-grid;place-items:center;flex:none}.C .vd::after{content:"";width:6px;height:6px;border-radius:50%;background:currentColor}.C .vd.v{color:#2f9e55}.C .vd.n{color:var(--chili)}
.C button{font:inherit;cursor:pointer;border:0;border-radius:10px;background:var(--leaf);color:#fff;padding:8px 14px;font-weight:600}.C button:disabled{opacity:.5;cursor:not-allowed}
.C :focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.C .ghost{background:transparent;color:var(--leaf);border:2px solid var(--leaf)}
.C .qty{display:flex;align-items:center;gap:10px}.C .qty button{width:34px;padding:6px 0}
.C .box{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:16px;margin-top:14px}
.C .trk{border-left:5px solid var(--gold)}.C .steps{display:flex;gap:6px;margin-top:10px}.C .steps span{flex:1;text-align:center;font-size:.82rem;padding:6px 0;border-radius:8px;background:var(--tint);color:var(--mute)}.C .steps span.on{background:var(--leaf);color:#fff}
.C .row{display:flex;justify-content:space-between;padding:4px 0}.C .tot{font-weight:800;font-size:1.2rem;border-top:2px solid var(--line);margin-top:6px;padding-top:8px}
.C .pays{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;margin-top:8px}.C .pays button{background:var(--tint);color:var(--ink);border:2px solid transparent}.C .pays button.on{border-color:var(--leaf)}.C .wide{width:100%;margin-top:10px}
.C input{font:inherit;width:100%;padding:10px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink)}
#cartbar{position:fixed;left:16px;right:16px;bottom:calc(66px + env(safe-area-inset-bottom,0px));max-width:528px;margin:auto;background:var(--hero);color:#fff;border-radius:16px;padding:14px 18px;display:flex;justify-content:space-between;box-shadow:0 10px 30px rgba(0,0,0,.3);z-index:9}
.C nav{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:1px solid var(--line);display:flex;padding-bottom:env(safe-area-inset-bottom,0px);z-index:10}
.C nav button{flex:1;background:none;color:var(--mute);border-radius:0;padding:14px 0}.C nav button.on{color:var(--leaf);box-shadow:inset 0 3px var(--gold)}
.C .badge{background:var(--gold);color:#16241c;border-radius:9px;padding:0 6px;font-size:.8rem;margin-left:4px}
.C .grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:300px;margin:12px auto}
.C .grid button{aspect-ratio:1;font-size:2rem;background:var(--card);color:var(--ink);border:2px solid var(--line);padding:0}
.C .mem{grid-template-columns:repeat(4,1fr)}.C .mem button{font-size:1.6rem}
.C .pw{font-size:1.4rem;font-weight:800;color:var(--leaf)}.C .note{color:var(--mute);font-size:.88rem}
</style></head><body>

<!-- =============== OWNER VIEW =============== -->
<div id="ownerView" class="O" hidden>
<header><h1 id="hTitle">My Restaurant – Owner</h1><span><a id="custLink" target="_blank">Open customer page ↗</a> · <label class="muted"><input type="checkbox" id="snd" checked> Sound</label> · <span class="muted" id="sales">Today: ₹0</span></span></header>
<main>
<p id="banner" class="hide"></p>
<div class="stats" id="stats"></div>
<section><h2>Waiter calls</h2><div id="calls"></div></section>
<section><h2>Tables</h2><p class="muted">Print each table’s QR code. Scanning it opens the customer menu for that table.</p><div class="tables" id="tables"></div></section>
<section><h2>Orders</h2><div class="tabs" id="otabs"></div><div id="orders"></div></section>
<section><h2>Menu</h2>
<div class="form"><input id="dName" placeholder="Dish name"><input id="dPrice" type="number" placeholder="Price ₹"><input id="dCat" placeholder="Category (e.g. Starters)" list="cats"><datalist id="cats"></datalist>
<select id="dVeg"><option value="">Veg or non-veg?</option><option value="v">Veg</option><option value="n">Non-veg</option></select><input id="dDesc" placeholder="Short description (optional)"></div>
<button onclick="addDish()">Add dish</button> <input id="mSearch" placeholder="Search menu" oninput="renderOMenu()">
<div id="oMenu"></div></section>
<section><h2>Payments</h2><p class="muted">Customers pay to this UPI ID through GPay, PhonePe or Paytm.</p>
<input id="upi" placeholder="UPI ID (e.g. name@okaxis)"> <input id="payee" placeholder="Name on account">
<button onclick="savePay()">Save payment details</button> <span id="payMsg" class="muted"></span></section>
<section><h2>Daily earnings</h2><div id="earnings"></div></section>
<section><h2>Orders by day</h2>
<input id="day" type="date" onchange="renderDay()"> <span id="dayTotal" class="muted"></span> <button class="alt" onclick="exportCsv()">Download all orders (CSV)</button>
<div id="dayList"></div></section>
<section><h2>Restaurant settings</h2><div class="form"><input id="sName" placeholder="Restaurant name"><input id="sGst" type="number" min="0" max="28" placeholder="GST %"><input id="sTables" type="number" min="1" max="60" placeholder="Number of tables"></div>
<input id="sNotice" placeholder="Message shown at the top of the customer page (optional)" style="width:100%;margin-bottom:10px">
<label class="chk"><input type="checkbox" id="sOpen" checked> Accepting orders</label>
<button onclick="saveSettings()">Save settings</button> <span id="setMsg" class="muted"></span></section>
<section><h2>WiFi password shown to customers</h2>
<input id="wifi" placeholder="WiFi password"> <button onclick="saveWifi()">Save password</button> <span id="wifiMsg" class="muted"></span></section>
</main></div>

<!-- =============== CUSTOMER VIEW =============== -->
<div id="custView" class="C" hidden>
<header class="hero"><div><div class="hrow"><div><h1 id="rname">Spice Garden</h1><p>Order from your phone</p></div><div class="tb"><small>Table</small><b id="tnum">1</b></div></div>
<div class="hbtns"><button id="callw" class="gold">🔔 Call waiter</button><button id="askbill" class="gold">🧾 Ask for bill</button><p id="callmsg" class="note" aria-live="polite"></p></div></div></header>
<main>
<div id="ann" class="ann" hidden></div>
<section id="cMenu"><div class="srch"><input id="q" type="search" placeholder="🔍 Search dishes" aria-label="Search dishes"></div><div id="trk"></div><div id="chips" class="chips"></div><div id="dishes"></div></section>
<section id="cBill" hidden></section>
<section id="cGames" hidden><h2>Play while your food is cooking</h2>
<div class="box"><b>Tic-tac-toe</b> <span class="note">You are ✕</span><div class="grid" id="ttt"></div><p id="tmsg" class="note"></p><button class="ghost" onclick="tttNew()">New game</button></div>
<div class="box"><b>Memory match</b> <span class="note">Find the pairs</span><div class="grid mem" id="mem"></div><p id="mmsg" class="note"></p><button class="ghost" onclick="memNew()">Shuffle</button></div></section>
<section id="cWifi" hidden><h2>Free WiFi</h2><div class="box" id="wbox"></div></section>
</main>
<button id="cartbar" data-t="cBill" hidden></button>
<nav><button data-t="cMenu" class="on">Menu</button><button data-t="cBill">Bill<span id="cnt" class="badge" hidden></span></button><button data-t="cGames">Games</button><button data-t="cWifi">WiFi</button></nav>
</div>

<script>
// ====== 1. Paste your Firebase config here (Firebase console → Project settings → Your apps) ======
const firebaseConfig = {
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  databaseURL: "PASTE_HERE",
  projectId: "PASTE_HERE"
};
// ====== Routing: QR link with ?table=N → customer page. Plain link → owner dashboard ======
const TABLE = new URLSearchParams(location.search).get('table');
const BASE = location.origin + location.pathname;
const $ = id => document.getElementById(id);
const esc = t => String(t ?? '').replace(/[&<>"']/g, c => '&#' + c.charCodeAt(0) + ';');
let db, setupError = '', SET = {};
try {
  if (JSON.stringify(firebaseConfig).includes('PASTE_HERE')) throw new Error('Firebase config is not filled in yet. Paste it at the top of the script.');
  firebase.initializeApp(firebaseConfig); db = firebase.database();
} catch (e) { setupError = 'Setup problem: ' + e.message; }
const fail = e => alertBox('Could not load data: ' + (/permission/i.test(e.message) ? 'database rules are blocking it. Allow read and write in Realtime Database rules.' : e.message));
function alertBox(t){ if (TABLE) { $('callmsg').textContent = t; } else { $('banner').textContent = t; $('banner').classList.remove('hide'); } }

/* ===================================== OWNER ===================================== */
let orders = {}, calls = {}, menu = {}, TABLES = 10, seenN = null, ofilter = 'all';
function beep(){ if(!$('snd').checked) return; try{const a=new AudioContext(),o=a.createOscillator();o.connect(a.destination);o.frequency.value=880;o.start();o.stop(a.currentTime+.4)}catch(e){} }
function initOwner(){
  document.body.className = 'O'; $('ownerView').hidden = false;
  $('custLink').href = BASE + '?table=1';
  if (setupError) return alertBox(setupError);
  db.ref('orders').on('value', s => { const n=Object.keys(s.val()||{}).length; if(seenN!==null&&n>seenN) beep(); seenN=n; orders=s.val()||{}; render(); }, fail);
  let first = true;
  db.ref('calls').on('value', s => { const c=s.val()||{}, before=Object.values(calls).filter(x=>!x.done).length; calls=c;
    if(!first && Object.values(c).filter(x=>!x.done).length>before) beep(); first=false; render(); }, fail);
  let filled = false;
  db.ref('settings').on('value', s => { SET=s.val()||{}; TABLES=+SET.tables||10; $('hTitle').textContent=(SET.name||'My Restaurant')+' – Owner'; document.title=$('hTitle').textContent;
    if(!filled){ filled=true; sName.value=SET.name||''; sGst.value=SET.gst??5; sTables.value=TABLES; sNotice.value=SET.notice||''; sOpen.checked=SET.open!==false;
      wifi.value=SET.wifi||''; upi.value=(SET.payment||{}).upi||''; payee.value=(SET.payment||{}).payee||''; }
    render(); }, fail);
  db.ref('menu').on('value', s => { menu=s.val()||{}; renderOMenu(); }, fail);
  day.value = new Date().toLocaleDateString('en-CA');
}
function render(){
  const open = Object.entries(calls).filter(([,c])=>!c.done);
  $('calls').innerHTML = open.length ? open.map(([id,c])=>`<div class="row"><b>Table ${esc(c.table)}</b><span class="muted">${c.type==='bill'?'Wants the bill':'Called waiter'} at ${new Date(c.time).toLocaleTimeString()}</span>
    <button onclick="db.ref('calls/${id}/done').set(true)">Mark attended</button></div>`).join('') : '<p class="muted">No one is waiting.</p>';
  const active = Object.entries(orders).filter(([,o])=>o.status!=='paid'&&o.status!=='cancelled').sort((a,b)=>b[1].time-a[1].time);
  const shown = active.filter(([,o])=>ofilter==='all'||o.status===ofilter);
  const c = k => k==='all'?active.length:active.filter(([,o])=>o.status===k).length;
  $('otabs').innerHTML = [['all','All'],['new','New'],['preparing','Preparing'],['served','Served']].map(([k,l])=>`<button class="${ofilter===k?'':'alt'}" onclick="ofilter='${k}';render()">${l} (${c(k)})</button>`).join('');
  let t = '';
  for (let i=1;i<=TABLES;i++){
    const calling=open.some(([,c])=>c.table==i), mine=active.filter(([,o])=>o.table==i), due=mine.reduce((s,[,o])=>s+(o.total||0),0);
    const url = BASE+'?table='+i, st = calling?'call':mine.length?'busy':'';
    t += `<div class="t ${st}"><a href="${url}" target="_blank">Table ${i}<small>${calling?'Calling!':mine.length?'₹'+due+' due':'Free'}</small></a><a class="qr" href="https://api.qrserver.com/v1/create-qr-code/?size=400x400&data=${encodeURIComponent(url)}" target="_blank">QR code</a>${mine.length?`<button onclick="payTable(${i})">Mark paid</button>`:''}</div>`;
  }
  $('tables').innerHTML = t;
  $('orders').innerHTML = shown.length ? shown.map(([id,o])=>{
    const items=(o.items||[]).map(x=>`${x.qty}× ${esc(x.name)}`).join(', ');
    const next=o.status==='new'?['preparing','Start preparing']:o.status==='preparing'?['served','Mark served']:['paid','Mark paid'];
    return `<div class="row"><div><b>Table ${esc(o.table)}</b> <span class="tag ${o.status}">${o.status}</span><br><span class="muted">${items} – ₹${o.total||0}${o.payment?' · '+esc(o.payment):''}</span></div>
      <span><button onclick="db.ref('orders/${id}/status').set('${next[0]}')">${next[1]}</button> <button class="alt" onclick="if(confirm('Cancel this order?'))db.ref('orders/${id}/status').set('cancelled')">Cancel</button></span></div>`}).join('')
    : '<p class="muted">No orders yet. New orders appear here instantly.</p>';
  const today=new Date().toDateString(), todays=Object.values(orders).filter(o=>new Date(o.time).toDateString()===today&&o.status!=='cancelled');
  const paid=todays.filter(o=>o.status==='paid').reduce((s,o)=>s+(o.total||0),0), unpaid=todays.filter(o=>o.status!=='paid').reduce((s,o)=>s+(o.total||0),0);
  $('sales').textContent = 'Today: ₹'+paid;
  const cnt={}; todays.forEach(o=>(o.items||[]).forEach(x=>cnt[x.name]=(cnt[x.name]||0)+x.qty));
  const top=Object.entries(cnt).sort((a,b)=>b[1]-a[1])[0];
  $('stats').innerHTML = [['₹'+paid,'Collected today'],['₹'+unpaid,'Still to collect'],[todays.length,'Orders today'],[todays.length?'₹'+Math.round((paid+unpaid)/todays.length):'–','Average order'],
    [top?esc(top[0]):'–',top?'Top dish today ('+top[1]+' sold)':'Top dish today'],[open.length,'Waiter calls waiting']].map(([v,l])=>`<div class="stat"><b>${v}</b><span>${l}</span></div>`).join('');
  renderDay(); renderEarnings();
}
function addDish(){
  const name=dName.value.trim(), price=Number(dPrice.value), category=dCat.value.trim()||'Other';
  if(!name||!price){ alert('Enter a dish name and price.'); return; }
  const d={name,price,category,available:true,desc:dDesc.value.trim()}; if(dVeg.value) d.veg=dVeg.value==='v';
  db.ref('menu').push(d); dName.value=dPrice.value=dDesc.value='';
}
function editDish(id){
  const d=menu[id]; if(!d) return;
  const name=prompt('Dish name',d.name); if(name===null) return;
  const price=prompt('Price ₹',d.price); if(price===null) return;
  const category=prompt('Category',d.category); if(category===null) return;
  const desc=prompt('Description (optional)',d.desc||''); if(desc===null) return;
  const veg=(prompt('Veg or non-veg? Type v or n, or leave empty',d.veg===true?'v':d.veg===false?'n':'')||'').trim().toLowerCase();
  if(!name.trim()||!Number(price)){ alert('A dish needs a name and a price.'); return; }
  db.ref('menu/'+id).update({name:name.trim(),price:Number(price),category:category.trim()||'Other',desc:desc.trim(),veg:veg==='v'?true:veg==='n'?false:null});
}
function renderOMenu(){
  const q=mSearch.value.trim().toLowerCase();
  $('cats').innerHTML=[...new Set(Object.values(menu).map(d=>d.category))].map(c=>`<option value="${esc(c)}">`).join('');
  const list=Object.entries(menu).filter(([,d])=>!q||(d.name+' '+d.category).toLowerCase().includes(q)).sort((a,b)=>(a[1].category||'').localeCompare(b[1].category||'')||a[1].name.localeCompare(b[1].name));
  $('oMenu').innerHTML = list.length ? list.map(([id,d])=>`<div class="row"><div><b>${d.veg===true?'🟢 ':d.veg===false?'🔴 ':''}${esc(d.name)}</b> – ₹${d.price}<br><span class="muted">${esc(d.category)}${d.desc?' · '+esc(d.desc):''}${d.available?'':' · Sold out'}</span></div>
    <div><button class="alt" onclick="db.ref('menu/${id}/available').set(${!d.available})">${d.available?'Mark sold out':'Mark available'}</button> <button class="alt" onclick="editDish('${id}')">Edit</button> <button class="alt" onclick="if(confirm('Delete this dish?'))db.ref('menu/${id}').remove()">Delete</button></div></div>`).join('')
    : '<p class="muted">'+(Object.keys(menu).length?'No dishes match your search.':'No dishes yet. Add your first dish above. Until then customers see a sample menu.')+'</p>';
}
function payTable(i){
  if(!confirm('Mark every open order on table '+i+' as paid?')) return;
  Object.entries(orders).filter(([,o])=>o.table==i&&o.status!=='paid'&&o.status!=='cancelled').forEach(([id])=>db.ref('orders/'+id+'/status').set('paid'));
}
function saveSettings(){
  const v={name:sName.value.trim(),gst:Math.max(0,Number(sGst.value)||0),tables:Math.min(60,Math.max(1,Math.round(Number(sTables.value))||10)),notice:sNotice.value.trim(),open:sOpen.checked};
  db.ref('settings').update(v).then(()=>setMsg.textContent='Saved',e=>setMsg.textContent='Could not save: '+e.message);
}
function savePay(){
  if(!/^[\w.\-]+@[\w]+$/.test(upi.value.trim())){ payMsg.textContent='Enter a valid UPI ID like name@okaxis'; return; }
  db.ref('settings/payment').set({upi:upi.value.trim(),payee:payee.value.trim()}).then(()=>payMsg.textContent='Saved');
}
function saveWifi(){ db.ref('settings/wifi').set(wifi.value).then(()=>wifiMsg.textContent='Saved'); }
function exportCsv(){
  const rows=[['Date','Time','Table','Items','Total','Status','Payment']];
  Object.values(orders).sort((a,b)=>a.time-b.time).forEach(o=>{const d=new Date(o.time);rows.push([d.toLocaleDateString('en-CA'),d.toLocaleTimeString(),o.table,(o.items||[]).map(x=>x.qty+'x '+x.name).join('; '),o.total||0,o.status,o.payment||''])});
  const csv=rows.map(r=>r.map(c=>'"'+String(c).replace(/"/g,'""')+'"').join(',')).join('\n');
  const a=document.createElement('a'); a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'})); a.download='orders.csv'; a.click();
}
function renderDay(){
  if(!day.value) return;
  const list=Object.values(orders).filter(o=>new Date(o.time).toLocaleDateString('en-CA')===day.value).sort((a,b)=>a.time-b.time);
  dayTotal.textContent=`${list.length} orders · ₹${list.filter(o=>o.status==='paid').reduce((s,o)=>s+(o.total||0),0)} collected`;
  dayList.innerHTML = list.length ? list.map(o=>`<div class="row"><div><b>Table ${esc(o.table)}</b> <span class="muted">${new Date(o.time).toLocaleTimeString()}</span><br><span class="muted">${(o.items||[]).map(x=>x.qty+'× '+esc(x.name)).join(', ')}</span></div><span>₹${o.total||0} <span class="tag ${o.status}">${o.status}</span></span></div>`).join('') : '<p class="muted">No orders on this day.</p>';
}
function renderEarnings(){
  const days={}; Object.values(orders).forEach(o=>{const k=new Date(o.time).toLocaleDateString('en-CA');days[k]=days[k]||{count:0,earned:0};days[k].count++;if(o.status==='paid')days[k].earned+=o.total||0});
  const keys=Object.keys(days).sort().reverse(), grand=keys.reduce((s,k)=>s+days[k].earned,0);
  earnings.innerHTML = keys.length ? keys.map(k=>`<div class="row" style="cursor:pointer" onclick="day.value='${k}';renderDay();day.scrollIntoView({behavior:'smooth'})"><div><b>${new Date(k+'T00:00').toLocaleDateString('en-IN',{weekday:'short',day:'numeric',month:'short',year:'numeric'})}</b><br><span class="muted">${days[k].count} orders</span></div><b>₹${days[k].earned}</b></div>`).join('')+`<div class="row"><b>Total</b><b>₹${grand}</b></div>` : '<p class="muted">Earnings appear here once orders are marked paid.</p>';
}

/* ===================================== CUSTOMER ===================================== */
const SAMPLE = [["Starters","Paneer Tikka",249,true],["Starters","Veg Spring Rolls",199,true],["Main Course","Butter Chicken",349,false],["Main Course","Paneer Butter Masala",299,true],["Main Course","Chicken Biryani",329,false],["Breads","Butter Naan",79,true],["Desserts","Gulab Jamun",129,true],["Drinks","Mango Lassi",149,true]]
  .map(([category,name,price,veg])=>({category,name,price,veg,available:true}));
const EMOJI = {Starters:'🥟','Main Course':'🍛',Breads:'🍞',Desserts:'🍮',Drinks:'🥤',Rice:'🍚',Biryani:'🍚'};
let DISHES = SAMPLE, cat = 'All', cart = {}, tab = 'cMenu', payWith = '', myOrders = {};
const gst = () => SET.gst ?? 5;
const sub = () => Object.entries(cart).reduce((t,[n,q])=>{const d=DISHES.find(x=>x.name===n);return t+(d?d.price*q:0)},0);
function initCustomer(){
  document.body.className = 'C'; $('custView').hidden = false; $('tnum').textContent = TABLE;
  renderCMenu(); tttNew(); memNew(); wifiDraw();
  if (setupError) return alertBox(setupError);
  db.ref('settings').on('value', s => { SET=s.val()||{}; $('rname').textContent=SET.name||'Spice Garden'; document.title=$('rname').textContent+' – Table '+TABLE;
    $('ann').hidden=!SET.notice; $('ann').textContent=SET.notice||''; wifiDraw(); renderCMenu(); }, fail);
  db.ref('menu').on('value', s => { const m=Object.values(s.val()||{}); DISHES = m.length ? m : SAMPLE; renderCMenu(); }, fail);
  db.ref('orders').orderByChild('table').equalTo(TABLE).on('value', s => { myOrders=s.val()||{}; renderTrack(); }, fail);
}
function renderCMenu(){
  const cats=['All',...new Set(DISHES.map(d=>d.category||'Other'))], q=$('q').value.trim().toLowerCase();
  $('chips').innerHTML = cats.map(c=>`<button class="chip ${c===cat?'on':''}" data-category="${esc(c)}">${esc(c)}</button>`).join('');
  const list = DISHES.filter(d=>(cat==='All'||d.category===cat)&&(!q||d.name.toLowerCase().includes(q)));
  $('dishes').innerHTML = list.length ? list.map(d=>{ const qty=cart[d.name]||0, off=d.available===false;
    return `<div class="dish ${off?'off':''}"><div class="em">${EMOJI[d.category]||'🍽️'}</div><div class="di"><b>${d.veg!=null?`<i class="vd ${d.veg?'v':'n'}" title="${d.veg?'Veg':'Non-veg'}"></i>`:''}${esc(d.name)}</b>${d.desc?`<span class="ds">${esc(d.desc)}</span>`:''}<span class="pr">₹${d.price}</span></div>
    ${off?'<span class="note">Sold out</span>':qty?`<div class="qty"><button data-name="${esc(d.name)}" data-change="-1">−</button><b>${qty}</b><button data-name="${esc(d.name)}" data-change="1">+</button></div>`:`<button data-name="${esc(d.name)}" data-change="1">Add</button>`}</div>`}).join('')
    : '<div class="box"><p>No dishes match your search.</p></div>';
  renderBill(); renderCartBar();
}
function renderBill(){
  const s=sub(), tax=Math.round(s*gst()/100), total=s+tax, count=Object.values(cart).reduce((a,b)=>a+b,0), closed=SET.open===false, upiOk=!!(SET.payment&&SET.payment.upi);
  $('cnt').hidden=!count; $('cnt').textContent=count;
  $('cBill').innerHTML = `<h2>Your order</h2>` + (!count ? `<div class="box"><p>No items yet. Add dishes from the menu.</p><button onclick="show('cMenu')">Open menu</button></div>` :
    `<div class="box">${Object.entries(cart).map(([n,q])=>{const d=DISHES.find(x=>x.name===n);return `<div class="row"><span>${esc(n)} × ${q}</span><span>₹${d?d.price*q:0}</span></div>`}).join('')}
    <div class="row note"><span>GST ${gst()}%</span><span>₹${tax}</span></div><div class="row tot"><span>Total</span><span>₹${total}</span></div></div>
    <div class="box"><b>How will you pay?</b><div class="pays">${[['upi','UPI app',!upiOk],['card','Card'],['cash','Cash']].map(([k,l,dis])=>`<button class="${payWith===k?'on':''}" ${dis?'disabled':''} onclick="payWith='${k}';renderBill()">${l}</button>`).join('')}</div>
    <p class="note">${payWith==='upi'?'Your UPI app opens after you place the order.':payWith?'Pay at the counter or to your waiter.':'Choose a payment method.'}</p>
    <button class="wide" id="place" ${closed||!payWith?'disabled':''} onclick="placeOrder(${total},${tax})">${closed?'Not taking orders right now':'Place order · ₹'+total}</button></div>`);
  renderTrack();
}
function renderCartBar(){
  const count=Object.values(cart).reduce((a,b)=>a+b,0), bar=$('cartbar');
  bar.hidden = !count || tab!=='cMenu';
  if(count) bar.innerHTML=`<span>${count} item${count>1?'s':''}</span><b>₹${sub()} · View order</b>`;
}
function renderTrack(){
  const act=Object.values(myOrders).filter(o=>o.status!=='paid'&&o.status!=='cancelled').sort((a,b)=>b.time-a.time);
  const steps=['new','preparing','served'], names=['Received','Cooking','Served'];
  $('trk').innerHTML = act.map(o=>`<div class="box trk"><b>Your order · ₹${o.total}</b><div class="note">${(o.items||[]).map(x=>x.qty+'× '+esc(x.name)).join(', ')}</div><div class="steps">${steps.map((s,i)=>`<span class="${steps.indexOf(o.status)>=i?'on':''}">${names[i]}</span>`).join('')}</div></div>`).join('');
}
function placeOrder(total,tax){
  const btn=$('place'); btn.disabled=true; btn.textContent='Sending…';
  const items=Object.entries(cart).map(([name,qty])=>({name,qty,price:(DISHES.find(d=>d.name===name)||{}).price||0}));
  db.ref('orders').push({table:TABLE,items,gst:tax,total,payment:payWith,status:'new',time:firebase.database.ServerValue.TIMESTAMP}).then(()=>{
    if(payWith==='upi'){ const p=SET.payment; location.href=`upi://pay?pa=${encodeURIComponent(p.upi)}&pn=${encodeURIComponent(p.payee||SET.name||'Restaurant')}&am=${total}&cu=INR&tn=${encodeURIComponent('Table '+TABLE)}`; }
    cart={}; payWith=''; renderCMenu(); show('cMenu'); $('callmsg').textContent='Order sent to the kitchen.';
  }, e=>{ btn.disabled=false; btn.textContent='Try again'; alertBox('Order not sent: '+e.message); });
}
function callStaff(type){
  if(!db) return;
  db.ref('calls').push({table:TABLE,type,time:Date.now(),done:false}).then(()=>$('callmsg').textContent=type==='bill'?'Your bill is on its way.':'A waiter is coming.', fail);
}
$('callw').onclick=()=>callStaff('waiter'); $('askbill').onclick=()=>callStaff('bill');
function wifiDraw(){ $('wbox').innerHTML = SET.wifi ? `<p class="note">Password</p><p class="pw">${esc(SET.wifi)}</p><button class="ghost" onclick="navigator.clipboard.writeText(SET.wifi).then(()=>this.textContent='Copied')">Copy password</button>` : '<p>Ask restaurant staff for the guest WiFi details.</p>'; }
function show(t){
  tab=t; ['cMenu','cBill','cGames','cWifi'].forEach(n=>$(n).hidden=n!==t);
  document.querySelectorAll('.C nav button').forEach(b=>b.classList.toggle('on',b.dataset.t===t)); renderCartBar(); scrollTo(0,0);
}
$('custView').addEventListener('click',e=>{
  const b=e.target.closest('button'); if(!b) return;
  if(b.dataset.category){ cat=b.dataset.category; renderCMenu(); }
  else if(b.dataset.name){ const n=b.dataset.name; cart[n]=(cart[n]||0)+Number(b.dataset.change); if(cart[n]<=0) delete cart[n]; renderCMenu(); }
  else if(b.dataset.t) show(b.dataset.t);
});
$('q').oninput=renderCMenu;

// ---- Tic-tac-toe ----
let B, over;
const LINES=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
const win=p=>LINES.some(l=>l.every(i=>B[i]===p));
function tttNew(){ B=Array(9).fill(''); over=false; $('tmsg').textContent='Your move.'; tttDraw(); }
function tttDraw(){ $('ttt').innerHTML=B.map((v,i)=>`<button onclick="tttMove(${i})" aria-label="Square ${i+1}">${v}</button>`).join(''); }
function tttMove(i){
  if(over||B[i]) return; B[i]='✕';
  if(win('✕')){ over=true; $('tmsg').textContent='You win! 🎉'; return tttDraw(); }
  const free=B.map((v,k)=>v?null:k).filter(k=>k!==null);
  if(free.length){ const pick=t=>free.find(k=>{B[k]=t;const w=win(t);B[k]='';return w;});
    const k=pick('◯')??pick('✕')??(free.includes(4)?4:free[Math.floor(Math.random()*free.length)]); B[k]='◯'; }
  if(win('◯')){ over=true; $('tmsg').textContent='Computer wins. Try again!'; }
  else if(!B.includes('')){ over=true; $('tmsg').textContent="It's a draw."; }
  tttDraw();
}
// ---- Memory match ----
let M, openC, moves, lock;
function memNew(){ M=[...'🍛🥟🍚🍞🍮🥤🌶️🧄'.match(/\p{Extended_Pictographic}\uFE0F?/gu)].flatMap(e=>[e,e]).sort(()=>Math.random()-.5).map(e=>({e,up:false,done:false})); openC=[]; moves=0; lock=false; $('mmsg').textContent=''; memDraw(); }
function memDraw(){ $('mem').innerHTML=M.map((c,i)=>`<button onclick="memFlip(${i})" aria-label="Card ${i+1}">${c.up||c.done?c.e:'❔'}</button>`).join(''); }
function memFlip(i){
  const c=M[i]; if(lock||c.up||c.done) return; c.up=true; openC.push(c); memDraw();
  if(openC.length<2) return; moves++;
  const [a,b]=openC; openC=[];
  if(a.e===b.e){ a.done=b.done=true; if(M.every(x=>x.done)) $('mmsg').textContent=`All pairs found in ${moves} moves!`; memDraw(); }
  else { lock=true; setTimeout(()=>{a.up=b.up=false;lock=false;memDraw();},700); }
}

/* ===================================== START ===================================== */
TABLE ? initCustomer() : initOwner();
</script>
</body></html>
