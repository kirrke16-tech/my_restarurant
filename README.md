# Attendance_Tracker
it display attendance of the class and its shows attendance percentage below 75%
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Attendance Tracker</title>
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f6f7f9;--card:#fff;--text:#1b1f24;--mute:#5f6b7a;--line:#dde2e8;--accent:#2563eb;--good:#15803d;--warn:#b45309;--bad:#b91c1c}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14171c;--card:#1d2229;--text:#e8ecf1;--mute:#9aa6b4;--line:#2f3741;--accent:#6b9bff;--good:#4ade80;--warn:#fbbf24;--bad:#f87171}}
:root[data-theme="dark"]{--bg:#14171c;--card:#1d2229;--text:#e8ecf1;--mute:#9aa6b4;--line:#2f3741;--accent:#6b9bff;--good:#4ade80;--warn:#fbbf24;--bad:#f87171}
*{box-sizing:border-box}html,body{margin:0}
body{background:var(--bg);color:var(--text);font:16px/1.5 system-ui,-apple-system,"Segoe UI",sans-serif;padding:16px}
main{max-width:860px;margin:0 auto;display:grid;gap:14px}
h1{font-size:22px;margin:0}h2{font-size:16px;margin:0 0 10px}
.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:16px}
label{display:block;font-size:13px;color:var(--mute);margin-bottom:4px}
input,textarea,button,select{font:inherit;color:var(--text);background:var(--bg);border:1px solid var(--line);border-radius:8px;padding:9px 11px}
input,textarea,select{width:100%}
button{cursor:pointer;background:var(--accent);color:#fff;border:0;font-weight:600}
button.ghost{background:transparent;color:var(--text);border:1px solid var(--line);font-weight:500}
.row{display:flex;gap:10px;flex-wrap:wrap;align-items:flex-end}.row>div{flex:1;min-width:140px}
.stats{display:flex;gap:10px;flex-wrap:wrap}.stat{flex:1;min-width:110px;border:1px solid var(--line);border-radius:10px;padding:10px}
.stat b{display:block;font-size:22px}.stat span{font-size:12px;color:var(--mute)}
.msg{font-size:14px;margin-top:8px;min-height:20px}.err{color:var(--bad)}.ok{color:var(--good)}
.scroll{overflow-x:auto}table{width:100%;border-collapse:collapse;font-size:14px}
th,td{text-align:left;padding:8px;border-bottom:1px solid var(--line);white-space:nowrap}
th{color:var(--mute);font-weight:600;font-size:12px}
.bar{height:6px;border-radius:3px;background:var(--line);min-width:70px;overflow:hidden}.bar i{display:block;height:100%}
.good{color:var(--good)}.warn{color:var(--warn)}.bad{color:var(--bad)}
.chip{display:inline-block;background:var(--bg);border:1px solid var(--line);border-radius:99px;padding:2px 9px;margin:2px;font-size:13px}
details summary{cursor:pointer;color:var(--mute);font-size:14px}
[hidden]{display:none!important}
.wrap{max-width:860px;margin:0 auto;display:grid;gap:18px}
.hero{text-align:center;padding:36px 8px 12px}.hero h1{font-size:34px;line-height:1.2;margin:0 0 10px}.hero p{color:var(--mute);font-size:18px;max-width:560px;margin:0 auto 22px}
a.btn{display:inline-block;background:var(--accent);color:#fff;text-decoration:none;padding:13px 26px;border-radius:10px;font-weight:600}
.feat{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px}
.feat .card h3{margin:0 0 6px;font-size:16px}.feat .card p{margin:0;color:var(--mute);font-size:14px}
.steps{display:grid;gap:10px;margin:0;padding:0;list-style:none;counter-reset:s}.steps li{counter-increment:s;display:flex;gap:12px;align-items:flex-start}
.steps li::before{content:counter(s);flex:0 0 28px;height:28px;border-radius:50%;background:var(--accent);color:#fff;font-weight:700;display:grid;place-items:center;font-size:14px}
.tag{display:inline-block;font-size:12px;border:1px solid var(--line);border-radius:99px;padding:1px 9px;color:var(--warn);margin-left:6px}
.back{display:inline-block;color:var(--accent);text-decoration:none;font-size:14px;margin-bottom:6px}
</style>
</head>
<body>
<div id="home" class="wrap">
<section class="hero"><h1>Attendance, done in seconds</h1><p>Type only the absent roll numbers. The whole class report, with every student’s attendance percentage, is ready instantly.</p><a class="btn" href="#tracker">Open the tracker</a></section>
<section class="feat">
<div class="card"><h3>Absent numbers only</h3><p>Enter who is missing, like 3, 7, 12-15. Everyone else is marked present.</p></div>
<div class="card"><h3>Instant percentages</h3><p>See each student’s present days, absent days and attendance %, colour-coded.</p></div>
<div class="card"><h3>Many classes</h3><p>Give each class its own name, roll list and records, and switch between them.</p></div>
<div class="card"><h3>Download reports</h3><p>Export the full report as a CSV file for sharing or printing.</p></div>
</section>
<section class="card"><h2>How it works</h2>
<ol class="steps"><li><div><b>Set up your class</b><br><span style="color:var(--mute)">Add the class name and number of students, and names if you like.</span></div></li>
<li><div><b>Enter the absent numbers</b><br><span style="color:var(--mute)">Pick the date, type the absent roll numbers and save.</span></div></li>
<li><div><b>Read the report</b><br><span style="color:var(--mute)">Check attendance percentages and spot students below 75%.</span></div></li></ol></section>
<section class="card"><h2>Coming soon <span class="tag">planned</span></h2><p style="margin:0;color:var(--mute)">Students log in with their name and scan a QR code to mark their own attendance, with each code valid for only 5 seconds.</p></section>
<p style="text-align:center;color:var(--mute);font-size:13px">Your data is saved in this browser on this device.</p>
</div>

<main id="app" hidden>
<div><a class="back" href="#home">← Home</a><h1>Attendance Tracker</h1><div id="cname" style="color:var(--mute);font-size:18px;font-weight:600"></div></div>

<section class="card">
<div class="row"><div style="flex:2"><label for="cls">Select class</label><select id="cls"></select></div><div style="flex:0;display:flex;gap:8px"><button id="newC">+ New class</button><button class="ghost" id="delC">Delete class</button></div></div>
</section>

<section class="card">
<h2>1. Class setup</h2>
<div class="row">
<div style="flex:2"><label for="cn">Class name</label><input id="cn" type="text" maxlength="60" placeholder="e.g. Class 10-A"></div>
<div><label for="n">Number of students (roll numbers 1 to N)</label><input id="n" type="number" min="1" max="500" value="30"></div>
<div style="flex:0"><button id="setN">Save</button></div>
</div>
<details style="margin-top:10px"><summary>Add names (optional)</summary>
<label for="names" style="margin-top:8px">One per line, like “1 Aman Sharma”</label>
<textarea id="names" rows="5" placeholder="1 Aman Sharma&#10;2 Riya Verma"></textarea>
<button id="setNames" style="margin-top:8px">Save names</button>
</details>
</section>

<section class="card">
<h2>2. Take today’s attendance</h2>
<div class="row">
<div><label for="date">Date</label><input id="date" type="date"></div>
<div style="flex:2"><label for="abs">Absent roll numbers (e.g. 3, 7, 12-15). Leave empty if all present.</label><input id="abs" type="text" inputmode="text" placeholder="3, 7, 12-15"></div>
<div style="flex:0"><button id="save">Save day</button></div>
</div>
<div class="msg" id="msg"></div>
</section>

<section class="card">
<h2>3. Attendance report</h2>
<div class="stats" id="stats"></div>
<div class="row" style="margin:12px 0 6px">
<div><label for="q">Find a roll number or name</label><input id="q" type="text"></div>
<div style="flex:0"><button class="ghost" id="csv">Download CSV</button></div>
</div>
<div class="scroll"><table><thead><tr><th>Roll</th><th>Name</th><th>Present</th><th>Absent</th><th>%</th><th></th></tr></thead><tbody id="rows"></tbody></table></div>
</section>

<section class="card">
<h2>Days recorded</h2>
<div id="days"></div>
</section>
</main>

<script>
const KEY="attendance_v1";
const blank=()=>({className:"",n:30,names:{},days:{}});
let ALL={current:"c1",classes:{c1:blank()}};
try{const r=localStorage.getItem(KEY);if(r){const p=JSON.parse(r);if(p&&p.classes&&p.classes[p.current])ALL=p;else if(p&&p.days)ALL={current:"c1",classes:{c1:p}}}}catch(e){}
let S=Object.assign(blank(),ALL.classes[ALL.current]);ALL.classes[ALL.current]=S;
const $=id=>document.getElementById(id);
function persist(){try{ALL.classes[ALL.current]=S;localStorage.setItem(KEY,JSON.stringify(ALL))}catch(e){say("Could not save in this browser.",1)}}
function say(t,bad){const m=$("msg");m.textContent=t;m.className="msg "+(bad?"err":"ok")}
function today(){const d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")}
function parse(txt){
  const out=new Set(),bad=[];
  txt.split(/[\s,;]+/).filter(Boolean).forEach(tok=>{
    const m=tok.match(/^(\d+)(?:-(\d+))?$/);
    if(!m){bad.push(tok);return}
    let a=+m[1],b=m[2]?+m[2]:a;if(a>b)[a,b]=[b,a];
    for(let i=a;i<=b;i++){if(i<1||i>S.n)bad.push(String(i));else out.add(i)}
  });
  return{list:[...out].sort((x,y)=>x-y),bad:[...new Set(bad)]}
}
function render(){
  $("cname").textContent=S.className||"";document.title=S.className?S.className+" – Attendance":"Attendance Tracker";const dates=Object.keys(S.days).sort(),total=dates.length,q=$("q").value.trim().toLowerCase();
  const absCount={};dates.forEach(d=>S.days[d].forEach(r=>absCount[r]=(absCount[r]||0)+1));
  let sum=0;const data=[];
  for(let r=1;r<=S.n;r++){
    const a=absCount[r]||0,p=total-a,pct=total?p/total*100:0;sum+=pct;
    data.push({r,name:S.names[r]||"",a,p,pct})
  }
  const avg=total&&S.n?sum/S.n:0,low=data.filter(x=>total&&x.pct<75).length;
  $("stats").innerHTML=`<div class="stat"><b>${S.n}</b><span>Students</span></div><div class="stat"><b>${total}</b><span>Days recorded</span></div><div class="stat"><b>${avg.toFixed(1)}%</b><span>Class average</span></div><div class="stat"><b>${low}</b><span>Below 75%</span></div>`;
  const cls=p=>p>=75?"good":p>=60?"warn":"bad",col=p=>p>=75?"var(--good)":p>=60?"var(--warn)":"var(--bad)";
  $("rows").innerHTML=data.filter(x=>!q||String(x.r)===q||x.name.toLowerCase().includes(q)).map(x=>
    `<tr><td>${x.r}</td><td>${esc(x.name)||"–"}</td><td>${x.p}</td><td>${x.a}</td><td class="${cls(x.pct)}"><b>${total?x.pct.toFixed(1)+"%":"–"}</b></td><td><div class="bar"><i style="width:${x.pct}%;background:${col(x.pct)}"></i></div></td></tr>`).join("");
  $("days").innerHTML=total?dates.slice().reverse().map(d=>{
    const a=S.days[d];
    return `<div style="padding:8px 0;border-bottom:1px solid var(--line)"><b>${d}</b> · ${S.n-a.length} present, ${a.length} absent <button class="ghost" style="padding:2px 8px;margin-left:6px" data-edit="${d}">Edit</button> <button class="ghost" style="padding:2px 8px" data-del="${d}">Delete</button><div>${a.length?a.map(r=>`<span class="chip">${r}</span>`).join(""):"<span style='color:var(--mute);font-size:13px'>No absentees</span>"}</div></div>`}).join(""):"<span style='color:var(--mute)'>No days yet.</span>";
}
function esc(s){return s.replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]))}
$("setN").onclick=()=>{const v=parseInt($("n").value,10);if(!(v>=1&&v<=500)){say("Enter a number from 1 to 500.",1);return}
  S.n=v;S.className=$("cn").value.trim();Object.keys(S.days).forEach(d=>S.days[d]=S.days[d].filter(r=>r<=v));persist();fillClasses();render();say("Class name and size saved.")};
$("setNames").onclick=()=>{const nm={};$("names").value.split("\n").forEach(l=>{const m=l.trim().match(/^(\d+)[\s.,:-]+(.+)$/);if(m)nm[+m[1]]=m[2].trim()});
  S.names=nm;persist();render();say("Names saved.")};
$("save").onclick=()=>{
  const d=$("date").value;if(!d){say("Pick a date.",1);return}
  const {list,bad}=parse($("abs").value);
  if(bad.length){say("Not valid (1 to "+S.n+"): "+bad.join(", "),1);return}
  const had=S.days[d]!==undefined;S.days[d]=list;persist();render();
  say((had?"Updated ":"Saved ")+d+": "+(S.n-list.length)+" present, "+list.length+" absent.");$("abs").value=""};
$("days").onclick=e=>{
  const ed=e.target.dataset.edit,dl=e.target.dataset.del;
  if(ed){$("date").value=ed;$("abs").value=S.days[ed].join(", ");window.scrollTo({top:0,behavior:"smooth"})}
  if(dl){const b=e.target;if(b.dataset.armed){delete S.days[dl];persist();render()}else{b.dataset.armed="1";b.textContent="Sure?";setTimeout(()=>{b.dataset.armed="";b.textContent="Delete"},3000)}}};
$("q").oninput=render;
$("csv").onclick=()=>{
  const dates=Object.keys(S.days).sort(),total=dates.length;
  let c="Roll,Name,Present,Absent,Percentage\n";
  for(let r=1;r<=S.n;r++){const a=dates.filter(d=>S.days[d].includes(r)).length;
    c+=`${r},"${(S.names[r]||"").replace(/"/g,'""')}",${total-a},${a},${total?((total-a)/total*100).toFixed(1):0}\n`}
  const b=new Blob([c],{type:"text/csv"}),u=URL.createObjectURL(b),a=document.createElement("a");
  a.href=u;a.download=(S.className?S.className.replace(/[^\w-]+/g,"_")+"_":"")+"attendance.csv";document.body.appendChild(a);a.click();a.remove();URL.revokeObjectURL(u)};
$("date").value=today();$("n").value=S.n;$("cn").value=S.className||"";
$("names").value=Object.keys(S.names).map(r=>r+" "+S.names[r]).join("\n");
function fillClasses(){$("cls").innerHTML=Object.keys(ALL.classes).map(id=>`<option value="${id}"${id===ALL.current?" selected":""}>${esc(ALL.classes[id].className||"Untitled class")}</option>`).join("")}
function syncUI(){$("n").value=S.n;$("cn").value=S.className||"";$("names").value=Object.keys(S.names).map(r=>r+" "+S.names[r]).join("\n");$("q").value="";$("abs").value="";say("");fillClasses();render()}
function switchTo(id){ALL.classes[ALL.current]=S;ALL.current=id;S=Object.assign(blank(),ALL.classes[id]);ALL.classes[id]=S;persist();syncUI()}
$("cls").onchange=e=>switchTo(e.target.value);
$("newC").onclick=()=>{const id="c"+Date.now();ALL.classes[ALL.current]=S;ALL.classes[id]=Object.assign(blank(),{className:"New class"});switchTo(id);$("cn").focus();$("cn").select();say("New class created. Set its name and size, then press Save.")};
$("delC").onclick=e=>{const b=e.target;if(Object.keys(ALL.classes).length<2){say("You need at least one class.",1);return}
 if(b.dataset.armed){delete ALL.classes[ALL.current];const nx=Object.keys(ALL.classes)[0];ALL.current=nx;S=Object.assign(blank(),ALL.classes[nx]);ALL.classes[nx]=S;persist();b.dataset.armed="";b.textContent="Delete class";syncUI()}
 else{b.dataset.armed="1";b.textContent="Sure? Deletes all its data";setTimeout(()=>{b.dataset.armed="";b.textContent="Delete class"},3000)}};
function route(){const t=location.hash==="#tracker";$("home").hidden=t;$("app").hidden=!t;window.scrollTo(0,0)}
addEventListener("hashchange",route);route();
fillClasses();render();
</script>
</body>
</html>
