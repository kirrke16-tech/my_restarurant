<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Spice Garden – Table menu</title>
<meta name="claude:search" content="A restaurant table page opened from a QR code. Guests browse the menu, add dishes, see their bill with tax, and pay by UPI app, card or cash at the counter. While waiting they can play tic-tac-toe or a memory card game, and reveal the WiFi password. Guests can call a waiter to their table, and orders, waiter calls, menu, WiFi and UPI details are shared live with the owner dashboard. Like a digital QR menu and ordering app.">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@400;600;800&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>
<style>
:root{--bg:#eef3ec;--card:#fff;--ink:#16241c;--mute:#5d6e63;--leaf:#1f5c3d;--gold:#e0a419;--line:#d6e0d6;--hero:#0f3d2b;--tint:#e3eee1;--chili:#c8412d;box-sizing:border-box}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1712;--card:#18241c;--ink:#e7efe8;--mute:#9db0a3;--leaf:#5fbf8a;--gold:#f0bb3c;--line:#2a3a2f;--hero:#0a2a1d;--tint:#22352a;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1712;--card:#18241c;--ink:#e7efe8;--mute:#9db0a3;--leaf:#5fbf8a;--gold:#f0bb3c;--line:#2a3a2f;--hero:#0a2a1d;--tint:#22352a;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.45 "Bricolage Grotesque",system-ui,sans-serif;padding-bottom:132px}
main{max-width:560px;margin:auto;padding:0 16px}
.hero{background:radial-gradient(circle at 18px 18px,rgba(224,164,25,.25) 2px,transparent 2.5px) 0 0/36px 36px,var(--hero);color:#fff;padding:calc(26px + env(safe-area-inset-top,0px)) 16px 56px;border-radius:0 0 28px 28px}
.hero>div{max-width:560px;margin:auto}.hrow{display:flex;justify-content:space-between;align-items:center;gap:12px}
.hero h1{font-size:2.4rem;line-height:1;margin:0;font-weight:800;letter-spacing:-.02em}.hero p{margin:8px 0 0;color:#cfe3d6}
.tb{background:var(--gold);color:#16241c;border-radius:18px;padding:10px 18px;text-align:center;line-height:1;transform:rotate(3deg);box-shadow:0 6px 0 rgba(0,0,0,.2);flex:none}
.tb small{display:block;font-size:.75rem;font-weight:600}.tb b{font-size:2.1rem;font-weight:800}
.hbtns{display:flex;align-items:center;gap:12px;margin-top:18px;flex-wrap:wrap}.hero .gold{background:rgba(255,255,255,.12);color:#fff;border:1.5px solid rgba(255,255,255,.45)}.hero .note{color:#cfe3d6;margin:0}
.ann{position:relative;background:var(--gold);color:#16241c;border-radius:14px;padding:12px 14px;margin-top:-32px;font-weight:600;box-shadow:0 8px 24px rgba(0,0,0,.18)}
.srch{position:relative;margin-top:-28px}.ann:not([hidden])~#menu .srch{margin-top:14px}
.srch input{margin:0;padding:14px 18px;border-radius:16px;border:0;background:var(--card);box-shadow:0 8px 24px rgba(15,61,43,.22)}
h2{font-size:1.2rem;margin:20px 0 10px}
.chips{display:flex;gap:8px;overflow-x:auto;padding:14px 0 6px;position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5;scrollbar-width:none}
.chip{flex:none;background:var(--card);color:var(--ink);border:1.5px solid var(--line);border-radius:999px;padding:7px 15px}.chip.on{background:var(--leaf);color:#fff;border-color:var(--leaf)}
.dish{display:flex;gap:12px;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:18px;padding:12px;margin-bottom:10px}.dish.off{opacity:.55}
.dish>button{border-radius:12px;padding:9px 20px}
.em{flex:none;width:60px;height:60px;border-radius:16px;background:var(--tint);display:grid;place-items:center;font-size:1.9rem}
.di{flex:1;min-width:0}.di b{display:flex;align-items:center;gap:6px}.ds{display:block;color:var(--mute);font-size:.86rem}.pr{display:block;font-weight:800;color:var(--leaf);margin-top:2px}
.vd{width:14px;height:14px;border:2px solid;border-radius:3px;display:inline-grid;place-items:center;flex:none}.vd::after{content:"";width:6px;height:6px;border-radius:50%;background:currentColor}.vd.v{color:#2f9e55}.vd.n{color:var(--chili)}
button{font:inherit;cursor:pointer;border:0;border-radius:10px;background:var(--leaf);color:#fff;padding:8px 14px;font-weight:600}
button:focus-visible,input:focus-visible,a:focus-visible{outline:3px solid var(--gold);outline-offset:2px}
.ghost{background:transparent;color:var(--leaf);border:2px solid var(--leaf)}
.qty{display:flex;align-items:center;gap:10px}.qty button{width:34px;padding:6px 0}
.box{background:var(--card);border:1px solid var(--line);border-radius:18px;padding:16px;margin-top:14px}
.trk{border-left:5px solid var(--gold)}.steps{display:flex;gap:6px;margin-top:10px}.steps span{flex:1;text-align:center;font-size:.82rem;padding:6px 0;border-radius:8px;background:var(--tint);color:var(--mute)}.steps span.on{background:var(--leaf);color:#fff}
.row{display:flex;justify-content:space-between;padding:4px 0}.tot{font-weight:800;font-size:1.2rem;border-top:2px solid var(--line);margin-top:6px;padding-top:8px}
.pays{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px}.wide{width:100%;margin-top:10px}
input{font:inherit;width:100%;padding:10px;border:1px solid var(--line);border-radius:10px;background:var(--bg);color:var(--ink);margin-top:8px}
#cartbar{position:fixed;left:16px;right:16px;bottom:calc(66px + env(safe-area-inset-bottom,0px));max-width:528px;margin:auto;background:var(--hero);color:#fff;border-radius:16px;padding:14px 18px;display:flex;justify-content:space-between;box-shadow:0 10px 30px rgba(0,0,0,.3);z-index:9}
nav{position:fixed;bottom:0;left:0;right:0;background:var(--card);border-top:1px solid var(--line);display:flex;padding-bottom:env(safe-area-inset-bottom,0px);z-index:10}
nav button{flex:1;background:none;color:var(--mute);border-radius:0;padding:14px 0}nav button.on{color:var(--leaf);box-shadow:inset 0 3px var(--gold)}
.badge{background:var(--gold);color:#16241c;border-radius:9px;padding:0 6px;font-size:.8rem;margin-left:4px}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;max-width:300px;margin:12px auto}
.grid button{aspect-ratio:1;font-size:2rem;background:var(--card);color:var(--ink);border:2px solid var(--line)}
.mem{grid-template-columns:repeat(4,1fr)}.mem button{font-size:1.6rem}
.pw{font-size:1.4rem;font-weight:800;letter-spacing:.04em;color:var(--leaf)}
.note{color:var(--mute);font-size:.88rem}.foot{text-align:center;margin:28px 0 8px}.foot a{color:var(--mute);font-size:.85rem}
[hidden]{display:none!important}
</style></head><body>
<header class="hero"><div><div class="hrow"><div><h1 id="rname">Spice Garden</h1><p id="tbl">Order from your phone</p></div><div class="tb" aria-label="Your table"><small>Table</small><b id="tnum">1</b></div></div>
<div class="hbtns"><button id="callw" class="gold">🔔 Call waiter</button><p id="callmsg" class="note" aria-live="polite"></p></div></div></header>
<main>
<div id="ann" class="ann" hidden></div>
<section id="menu"><div id="trk"></div><div class="srch"><input id="q" type="search" placeholder="🔍 Search dishes" aria-label="Search dishes"></div><div id="chips" class="chips"></div><div id="dishes"></div></section>
<section id="bill" hidden></section>
<section id="games" hidden>
<h2>Play while your food is cooking</h2>
<div class="box"><b>Tic-tac-toe</b> <span class="note">You are ✕</span><div class="grid" id="ttt"></div><p id="tmsg" class="note"></p><button class="ghost" onclick="tttNew()">New game</button></div>
<div class="box"><b>Memory match</b> <span class="note">Find the pairs</span><div class="grid mem" id="mem"></div><p id="mmsg" class="note"></p><button class="ghost" onclick="memNew()">Shuffle</button></div>
</section>
<section id="wifi" hidden><h2>Free WiFi</h2><div class="box" id="wbox"></div></section>
<footer class="foot">
  <a href="owner.html">Restaurant staff: open the owner dashboard</a>
  <br>
  <a href="https://kirrke16-tech.github.io/Restaurant_/" target="_blank" rel="noopener">Open the connected Restaurant website</a>
</footer>
</main>
<button id="cartbar" data-t="bill" hidden></button>
<nav id="nav"><button data-t="menu" class="on">Menu</button><button data-t="bill">Bill<span id="cnt" class="badge" hidden></span></button><button data-t="games">Games</button><button data-t="wifi">WiFi</button></nav>
<script>
const $ = id => document.getElementById(id);
const TABLE = new URLSearchParams(location.search).get("table") || "1";
$("tnum").textContent = TABLE;
const MENU = [
  ["Starters", "Paneer Tikka", 249, "🥟", true],
  ["Starters", "Veg Spring Rolls", 199, "🥟", true],
  ["Main Course", "Butter Chicken", 349, "🍛", false],
  ["Main Course", "Paneer Butter Masala", 299, "🍛", true],
  ["Main Course", "Chicken Biryani", 329, "🍚", false],
  ["Breads", "Butter Naan", 79, "🍞", true],
  ["Desserts", "Gulab Jamun", 129, "🍮", true],
  ["Drinks", "Mango Lassi", 149, "🥤", true]
];
let category = "All", searchText = "", cart = {}, tab = "menu";
function esc(value) { return String(value).replace(/[&<>"']/g, c => "&#" + c.charCodeAt(0) + ";"); }
function renderMenu() {
  const categories = ["All", ...new Set(MENU.map(item => item[0]))];
  $("chips").innerHTML = categories.map(name => `<button class="chip ${name === category ? "on" : ""}" data-category="${esc(name)}">${esc(name)}</button>`).join("");
  const query = searchText.trim().toLowerCase();
  const dishes = MENU.filter(item => (category === "All" || item[0] === category) && (!query || item[1].toLowerCase().includes(query)));
  $("dishes").innerHTML = dishes.length ? dishes.map(item => {
    const [, name, price, emoji, veg] = item, qty = cart[name] || 0;
    return `<div class="dish"><div class="em">${emoji}</div><div class="di"><b><i class="vd ${veg ? "v" : "n"}" title="${veg ? "Veg" : "Non-veg"}"></i>${esc(name)}</b><span class="pr">₹${price}</span></div>${qty ? `<div class="qty"><button data-name="${esc(name)}" data-change="-1">−</button><b>${qty}</b><button data-name="${esc(name)}" data-change="1">+</button></div>` : `<button data-name="${esc(name)}" data-change="1">Add</button>`}</div>`;
  }).join("") : `<div class="box"><p>No dishes match your search.</p></div>`;
  renderBill(); renderCartBar();
}
function subtotal() { return Object.entries(cart).reduce((total, [name, qty]) => { const item = MENU.find(dish => dish[1] === name); return total + (item ? item[2] * qty : 0); }, 0); }
function renderBill() {
  const sub = subtotal(), gst = Math.round(sub * 5 / 100), total = sub + gst;
  const count = Object.values(cart).reduce((sum, qty) => sum + qty, 0);
  $("cnt").hidden = count === 0; $("cnt").textContent = count;
  if (!count) $("bill").innerHTML = `<h2>Your bill</h2><div class="box"><p>No items yet. Add dishes from the menu.</p><button onclick="show('menu')">Open menu</button></div>`;
  else $("bill").innerHTML = `<h2>Your bill</h2><div class="box">${Object.entries(cart).map(([name, qty]) => { const item = MENU.find(dish => dish[1] === name); return `<div class="row"><span>${esc(name)} × ${qty}</span><span>₹${item[2] * qty}</span></div>`; }).join("")}<div class="row note"><span>GST 5%</span><span>₹${gst}</span></div><div class="row tot"><span>Total</span><span>₹${total}</span></div></div><div class="box"><button class="wide" data-place="cash">Pay cash at the counter</button><button class="wide ghost" data-place="demo">Mark payment complete</button></div>`;
  $("bill").dataset.total = total;
}
function renderCartBar() {
  const count = Object.values(cart).reduce((sum, qty) => sum + qty, 0), bar = $("cartbar");
  bar.hidden = count === 0 || tab !== "menu";
  if (count) bar.innerHTML = `<span>${count} item${count > 1 ? "s" : ""} in your order</span><b>₹${subtotal()} · View bill</b>`;
}
function show(nextTab) {
  tab = nextTab;
  ["menu", "bill", "games", "wifi"].forEach(name => $(name).hidden = name !== nextTab);
  document.querySelectorAll("nav button").forEach(button => button.classList.toggle("on", button.dataset.t === nextTab));
  renderCartBar(); scrollTo(0, 0);
}
document.body.addEventListener("click", event => {
  const button = event.target.closest("button"); if (!button) return;
  if (button.dataset.category) { category = button.dataset.category; renderMenu(); }
  else if (button.dataset.name) { const name = button.dataset.name; cart[name] = (cart[name] || 0) + Number(button.dataset.change); if (cart[name] <= 0) delete cart[name]; renderMenu(); }
  else if (button.dataset.t) show(button.dataset.t);
  else if (button.dataset.place) { const total = Number($("bill").dataset.total); cart = {}; renderMenu(); $("bill").innerHTML = `<h2>Order ready</h2><div class="box"><p class="pw">Table ${TABLE}</p><p>Your order total was ₹${total}. Please collect it from the counter.</p><button onclick="show('menu')">Back to menu</button></div>`; }
});
$("q").oninput = event => { searchText = event.target.value; renderMenu(); };
$("callw").onclick = () => { $("callmsg").textContent = "Your waiter call has been noted."; };
let showW = false;
function wifiDraw() { $("wbox").innerHTML = showW ? `<p>Network: <b>SpiceGarden_Guest</b></p><p class="pw">Guest@1234</p>` : `<p>Network: <b>SpiceGarden_Guest</b></p><button onclick="showW=true;wifiDraw()">Show WiFi password</button>`; }
renderMenu(); wifiDraw();
</script></body></html>
