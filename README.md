this shows restaurant 
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
  firebase.initializeApp({ /* your config from Firebase */ });
  const db = firebase.firestore();
</script>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Spice Garden – Table menu</title>
<meta name="claude:search" content="A restaurant table page opened from a QR code. Guests browse the menu, add dishes, see their bill with tax, and pay by UPI app, card or cash at the counter. While waiting they can play tic-tac-toe or a memory card game, and reveal the WiFi password. Guests can call a waiter to their table, and a separate owner dashboard lets the owner add or remove dishes, which then show on the customer page. Like a digital QR menu and ordering app.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#eef3ec;--card:#fff;--ink:#16241c;--mute:#5d6e63;--leaf:#1f5c3d;--gold:#e0a419;--line:#d6e0d6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1712;--card:#18241c;--ink:#e7efe8;--mute:#9db0a3;--leaf:#5fbf8a;--gold:#f0bb3c;--line:#2a3a2f;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1712;--card:#18241c;--ink:#e7efe8;--mute:#9db0a3;--leaf:#5fbf8a;--gold:#f0bb3c;--line:#2a3a2f;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "Bricolage Grotesque",system-ui,sans-serif;padding-bottom:84px}
main{max-width:560px;margin:auto;padding:0 16px}
header{padding:22px 0 6px}header h1{font-size:2rem;margin:0;font-weight:800;color:var(--leaf)}header p{margin:2px 0 0;color:var(--mute)}
h2{font-size:1.15rem;margin:22px 0 8px}
.item{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid var(--line)}
.item span{display:block;color:var(--mute);font-size:.9rem}
button{font:inherit;cursor:pointer;border:0;border-radius:10px;background:var(--leaf);color:#fff;padding:8px 14px;font-weight:600}
button:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.ghost{background:transparent;color:var(--leaf);border:2px solid var(--leaf)}
.qty{display:flex;align-items:center;gap:10px}.qty button{width:34px;padding:6px 0}
.box{background:var(--card);border-radius:14px;padding:16px;margin-top:14px}
.row{display:flex;justify-content:space-between;padding:4px 0}.tot{font-weight:800;font-size:1.2rem;border-top:2px solid var(--line);margin-top:6px;padding-top:8px}
.pays{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}.wide{width:100%;margin-top:10px}
input{font:inherit;width:100%;padding:10px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);margin-top:8px}
nav{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:1px solid var(--line);display:flex;padding-bottom:env(safe-area-inset-bottom,0px)}
nav button{flex:1;background:none;color:var(--mute);border-radius:0;padding:14px 0}nav button.on{color:var(--leaf);box-shadow:inset 0 3px var(--gold)}
.badge{background:var(--gold);color:#16241c;border-radius:9px;padding:0 6px;font-size:.8rem;margin-left:4px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:300px;margin:12px auto}
.grid button{aspect-ratio:1;font-size:2rem;background:var(--card);color:var(--ink);border:2px solid var(--line)}
.mem{grid-template-columns:repeat(4,1fr)}.mem button{font-size:1.6rem}
.pw{font-size:1.4rem;font-weight:800;letter-spacing:.04em;color:var(--leaf)}
.note{color:var(--mute);font-size:.88rem}
.own main>header,.own nav,.own #menu,.own #bill,.own #games,.own #wifi,body:not(.own) #owner{display:none!important}
.own{padding-bottom:24px}#owner header h1{color:var(--ink)}#owner header p{color:var(--leaf);font-weight:600}
[hidden]{display:none!important}
</style></head><body>
<main>
<header><h1>Spice Garden</h1><p>Table 7 · Order from your phone</p><button id="callw" class="ghost" style="margin-top:10px">🔔 Call waiter</button><p id="callmsg" class="note" aria-live="polite"></p></header>
<section id="menu"></section>
<section id="bill" hidden></section>
<section id="games" hidden>
<h2>Play while your food is cooking</h2>
<div class="box"><b>Tic-tac-toe</b> <span class="note">You are ✕</span><div class="grid" id="ttt"></div><p id="tmsg" class="note"></p><button class="ghost" onclick="tttNew()">New game</button></div>
<div class="box"><b>Memory match</b> <span class="note">Find the pairs</span><div class="grid mem" id="mem"></div><p id="mmsg" class="note"></p><button class="ghost" onclick="memNew()">Shuffle</button></div>
</section>
<section id="wifi" hidden>
<h2>Free WiFi</h2>
<div class="box"><p>Network: <b>SpiceGarden_Guest</b></p>
<button id="wbtn" onclick="showPw()">Show WiFi password</button>
<div id="wpw" hidden><p class="pw">spice2026</p><button class="ghost" onclick="copyPw()">Copy password</button><p class="note">Open your phone’s WiFi settings, pick SpiceGarden_Guest and paste the password.</p></div></div>
</section>
<section id="owner"></section>
</main>
<nav id="nav"><button data-t="menu" class="on">Menu</button><button data-t="bill">Bill<span id="cnt" class="badge" hidden></span></button><button data-t="games">Games</button><button data-t="wifi">WiFi</button></nav>
<script type="application/json" id="menudata" data-own>[["Starters",[["Paneer Tikka",220],["Veg Spring Rolls",180],["Chicken 65",260]]],["Mains",[["Butter Chicken",340],["Dal Makhani",240],["Veg Biryani",260],["Butter Naan",50]]],["Drinks",[["Masala Chai",40],["Fresh Lime Soda",80],["Mango Lassi",110]]],["Desserts",[["Gulab Jamun",90],["Kulfi",100]]]]</script>
<script data-own>
const SRC=(()=>{const d=document.documentElement.cloneNode(true);d.querySelectorAll("script:not([data-own])").forEach(s=>s.remove());return"<!DOCTYPE html>\n"+d.outerHTML})();
let M=JSON.parse(document.getElementById("menudata").textContent),P={};
const esc=s=>String(s).replace(/[&<>"']/g,c=>"&#"+c.charCodeAt(0)+";");
let cart={},payMode="";const $=id=>document.getElementById(id);
const ctl=n=>{const e=esc(n);return cart[n]?`<div class="qty"><button data-n="${e}" data-d="-1" aria-label="Remove one">−</button><b>${cart[n]}</b><button data-n="${e}" data-d="1" aria-label="Add one">+</button></div>`:`<button data-n="${e}" data-d="1">Add</button>`};
function render(){P={};M.forEach(([,i])=>i.forEach(([n,p])=>P[n]=p));for(const n in cart)if(!(n in P))delete cart[n];
 $("menu").innerHTML=M.map(([c,it])=>`<h2>${esc(c)}</h2>`+it.map(([n,p])=>`<div class="item"><div><b>${esc(n)}</b><span>₹${p}</span></div>${ctl(n)}</div>`).join("")).join("");
 const k=Object.keys(cart),c=k.reduce((a,n)=>a+cart[n],0);$("cnt").hidden=!c;$("cnt").textContent=c;
 if(!k.length){$("bill").innerHTML=`<h2>Your bill</h2><div class="box"><p>No items yet. Add dishes from the menu.</p><button onclick="show('menu')">Open menu</button></div>`;return}
 const sub=k.reduce((a,n)=>a+P[n]*cart[n],0),gst=Math.round(sub*.05),tot=sub+gst;
 $("bill").innerHTML=`<h2>Your bill</h2><div class="box">${k.map(n=>`<div class="row"><span>${esc(n)} × ${cart[n]}</span><span>₹${P[n]*cart[n]}</span></div>`).join("")}
 <div class="row note"><span>GST 5%</span><span>₹${gst}</span></div><div class="row tot"><span>Total</span><span>₹${tot}</span></div></div>
 <div class="box"><b>Pay with an app</b><div class="pays" style="margin-top:10px">${["GPay","PhonePe","Paytm"].map(a=>`<button class="ghost" data-pay="${a}">${a}</button>`).join("")}</div><div id="upi" class="box" style="padding:8px 0" hidden></div>
 <button class="ghost wide" data-pay="card">Pay by card</button>
 <div id="cardf" ${payMode=="card"?"":"hidden"}><input id="cn" inputmode="numeric" placeholder="Card number"><div style="display:flex;gap:8px"><input id="ce" placeholder="MM/YY"><input id="cv" inputmode="numeric" placeholder="CVV"></div><p id="cerr" class="note"></p><button class="wide" data-pay="cardgo">Pay ₹${tot}</button></div>
 <button class="wide" data-pay="cash">Pay cash at the counter</button></div><p class="note">App buttons open the app with the amount filled in. Card payment is a demo.</p>`;
 $("bill").dataset.tot=tot}
function done(m){const t=$("bill").dataset.tot,o=Math.floor(1000+Math.random()*9000);cart={};payMode="";render();
 $("bill").innerHTML=`<h2>Order placed</h2><div class="box"><p class="pw">Order #${o}</p><p>${m=="cash"?`Show this order number at the bill counter and pay ₹${t} in cash.`:`Paid ₹${t} with ${m}.`} Your food is being prepared.</p><button onclick="show('games')">Play a game while you wait</button></div>`}
const VPA="spicegarden@okaxis";
function openApp(a){const t=$("bill").dataset.tot,q=`pa=${VPA}&pn=Spice%20Garden&am=${t}.00&cu=INR&tn=Table%207%20order`,u={GPay:"tez://upi/pay?",PhonePe:"phonepe://pay?",Paytm:"paytmmp://pay?"}[a]+q;
 const l=document.createElement("a");l.href=u;l.target="_top";document.body.appendChild(l);l.click();l.remove();
 $("upi").hidden=false;$("upi").innerHTML=`<p>Finish paying ₹${t} in ${a}, then come back here.</p><button class="wide" data-pay="ok:${a}">I’ve paid</button><p><a href="${u}" target="_top">Open ${a} again</a></p><p class="note">App didn’t open? Pay ₹${t} to UPI ID <b>${VPA}</b> from any UPI app.</p>`}
document.body.addEventListener("click",e=>{const b=e.target.closest("button");if(!b)return;
 if(b.dataset.n){const n=b.dataset.n;cart[n]=(cart[n]||0)+ +b.dataset.d;if(cart[n]<=0)delete cart[n];render()}
 else if(b.dataset.t)show(b.dataset.t);
 else if(b.dataset.done){const id=b.dataset.done;dbP.then(db=>db?.collection("calls").doc(id).delete()).catch(()=>{})}
 else if(b.dataset.del){const[c,i]=b.dataset.del.split(",").map(Number);M[c][1].splice(i,1);if(!M[c][1].length)M.splice(c,1);render();ownDraw()}
 else if(b.dataset.pay){const p=b.dataset.pay;
  if(p=="card"){payMode="card";$("cardf").hidden=false}
  else if(p=="cardgo"){if($("cn").value.replace(/\D/g,"").length<12||!/^\d\d\/\d\d$/.test($("ce").value)||$("cv").value.length<3){$("cerr").textContent="Check the card number, expiry (MM/YY) and CVV."}else done("card")}
  else if(p=="cash")done(p);else if(p.startsWith("ok:"))done(p.slice(3));else openApp(p)}});
function show(t){["menu","bill","games","wifi"].forEach(s=>$(s).hidden=s!=t);document.querySelectorAll("nav button").forEach(b=>b.classList.toggle("on",b.dataset.t==t));scrollTo(0,0)}
function showPw(){$("wpw").hidden=false;$("wbtn").hidden=true}
function copyPw(){try{navigator.clipboard.writeText("spice2026")}catch(e){}}
// Tic-tac-toe
let B,over;const L=[[0,1,2],[3,4,5],[6,7,8],[0,3,6],[1,4,7],[2,5,8],[0,4,8],[2,4,6]];
const win=s=>L.find(l=>l.every(i=>B[i]==s));
function tttNew(){B=Array(9).fill("");over=false;$("tmsg").textContent="Your turn.";tttDraw()}
function tttDraw(){$("ttt").innerHTML=B.map((v,i)=>`<button onclick="tttPlay(${i})" aria-label="Square ${i+1}">${v}</button>`).join("")}
function pick(s){for(const l of L){const v=l.map(i=>B[i]);if(v.filter(x=>x==s).length==2&&v.includes(""))return l[v.indexOf("")]}}
function tttPlay(i){if(over||B[i])return;B[i]="✕";
 if(win("✕")){over=true;$("tmsg").textContent="You win!"}
 else if(B.every(x=>x)){over=true;$("tmsg").textContent="Draw."}
 else{let m=pick("○")??pick("✕")??(B[4]?null:4);if(m==null){const e=B.map((v,i)=>v?-1:i).filter(i=>i>=0);m=e[Math.floor(Math.random()*e.length)]}B[m]="○";
  if(win("○")){over=true;$("tmsg").textContent="The chef wins this one."}else if(B.every(x=>x)){over=true;$("tmsg").textContent="Draw."}}
 tttDraw()}
// Memory
let C,open=[],found=0,moves=0;
function memNew(){C=[..."🍛🥟🍋🌶️🥭🍵".match(/\p{Extended_Pictographic}\uFE0F?/gu)].flatMap(x=>[x,x]).sort(()=>Math.random()-.5);open=[];found=0;moves=0;$("mmsg").textContent="";memDraw()}
function memDraw(){$("mem").innerHTML=C.map((v,i)=>`<button onclick="flip(${i})" aria-label="Card">${open.includes(i)||v==null?(v??"✓"):""}</button>`).join("")}
function flip(i){if(open.length==2||open.includes(i)||C[i]==null)return;open.push(i);memDraw();
 if(open.length==2){moves++;const[a,b]=open;setTimeout(()=>{if(C[a]==C[b]){C[a]=C[b]=null;found++}open=[];memDraw();if(found==6)$("mmsg").textContent=`All pairs found in ${moves} moves!`},600)}}
// Owner: edit menu, then publish it for every guest
let A=null;
function ownDraw(){$("owner").innerHTML=`<header><h1>Owner dashboard</h1><p>Spice Garden menu</p></header><p class="note">Changes appear on the customer page when you tap Save menu. <a href="#">Open customer page</a></p><div class="box"><b>Waiter calls</b><div id="calls" class="note" aria-live="polite">No calls right now.</div></div>`+M.map(([c,it],ci)=>`<div class="box"><b>${esc(c)}</b>${it.map(([n,p],ii)=>`<div class="row"><span>${esc(n)} – ₹${p}</span><button class="ghost" data-del="${ci},${ii}">Remove</button></div>`).join("")}</div>`).join("")+
 `<div class="box"><b>Add a dish</b><input id="ocat" list="cats" placeholder="Category, e.g. Starters"><datalist id="cats">${M.map(([c])=>`<option value="${esc(c)}">`).join("")}</datalist><input id="oname" placeholder="Dish name"><input id="oprice" inputmode="numeric" placeholder="Price in ₹"><p id="oerr" class="note"></p><button class="wide" onclick="ownAdd()">Add dish</button></div><button class="wide" onclick="ownSave()">Save menu</button><p id="osave" class="note"></p>`;drawCalls()}
function ownAdd(){const c=$("ocat").value.trim(),n=$("oname").value.trim(),p=Math.round(+$("oprice").value);
 if(!c||!n||!(p>0)){$("oerr").textContent="Enter a category, a dish name and a price above 0.";return}
 if(n in P){$("oerr").textContent="That dish is already on the menu.";return}
 let g=M.find(([x])=>x.toLowerCase()==c.toLowerCase());if(!g){g=[c,[]];M.push(g)}g[1].push([n,p]);render();ownDraw()}
async function ownSave(){$("osave").textContent="Saving…";try{await A.publish(SRC.replace(/(<script type="application\/json" id="menudata" data-own>)[\s\S]*?(<\/script>)/,(m,a,z)=>a+JSON.stringify(M).replace(/</g,"\\u003c")+z))}catch(e){$("osave").textContent=e&&e.code=="conflict"?"Someone else saved first. Reload and try again.":"Menu not saved. Try again."}}
async function ownGate(){if(A){ownDraw();return}
 $("owner").innerHTML=`<header><h1>Owner dashboard</h1><p>Checking access…</p></header>`;
 try{const u=await window.claude?.use("user");if(await u?.canEdit())A=await window.claude.use("artifact")}catch(e){}
 if(A){ownDraw();if(!unsub)subCalls()}else $("owner").innerHTML=`<header><h1>Owner dashboard</h1><p>Only the restaurant owner can open this page.</p></header><button onclick="location.hash=''">Open the menu</button>`}
function route(){const o=location.hash=="#owner";document.body.classList.toggle("own",o);if(o)ownGate();else show("menu")}
addEventListener("hashchange",route);
// Call waiter
let DB=null,CALLS=[],unsub=null;const dbP=(async()=>{try{DB=await window.claude?.use("db")}catch(e){}return DB||null})();
const callFail=()=>{$("callmsg").textContent="Couldn’t reach the staff. Please wave to a waiter.";$("callw").disabled=false};
$("callw").onclick=async()=>{$("callw").disabled=true;$("callmsg").textContent="Calling a waiter…";
 const db=DB||await Promise.race([dbP,new Promise(r=>setTimeout(()=>r(null),8000))]);if(!db)return callFail();
 try{await db.collection("calls").doc("table-7").set({table:"7",at:Date.now()});$("callmsg").textContent="A waiter is on the way.";setTimeout(()=>{$("callw").disabled=false;$("callmsg").textContent=""},60000)}catch(e){callFail()}};
async function subCalls(){const db=await dbP;if(!db||unsub)return;unsub=db.collection("calls").onSnapshot(s=>{const n=s.docs.length;if(n>CALLS.length)try{navigator.vibrate&&navigator.vibrate(300)}catch(e){}
 CALLS=s.docs.map(d=>({id:d.id,...d.data()})).sort((a,b)=>a.at-b.at);drawCalls()},()=>{})}
function drawCalls(){const el=$("calls");if(!el)return;el.innerHTML=CALLS.length?CALLS.map(c=>`<div class="row"><span><b>Table ${esc(c.table)}</b> called ${Math.max(0,Math.round((Date.now()-c.at)/60000))} min ago</span><button data-done="${esc(c.id)}">Done</button></div>`).join(""):"No calls right now."}
setInterval(drawCalls,30000);
render();tttNew();memNew();route();

db.collection("orders").add({ table: 7, items: cart, total, status: "new", time: Date.now() });
db.collection("calls").add({ table: 7, time: Date.now() }); // Call waiter button
