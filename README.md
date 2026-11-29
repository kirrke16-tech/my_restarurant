# Attendance_Tracker
it display attendance of the class and its shows attendance percentage below 75%
<section class="candidates">
  <p class="course">FoCP (CSE-1003)</p>
  <div class="cards">
    <div class="card">
      <span class="label">Candidate one</span>
      <h3>Vijay kiran Kondragunta</h3>
      <p>Scholar number: 26U010126</p>
    </div>
    <div class="card">
      <span class="label">Candidate two</span>
      <h3>Geethesh Anumalasetty</h3>
      <p>Scholar number: 26U010132</p>
    </div>
  </div>
</section>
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
.ro .pro{display:none!important}.role{display:inline-block;font-size:12px;border:1px solid var(--line);border-radius:99px;padding:2px 10px;color:var(--mute);margin-top:6px}
.back{display:inline-block;color:var(--accent);text-decoration:none;font-size:14px;margin-bottom:6px}
</style>
</head>
<body>
<div id="home" class="wrap">
<section class="hero"><h1>Attendance, done in seconds</h1><p>Type only the absent scholar numbers. The whole class report, with every student’s attendance percentage, is ready instantly.</p></section>
<section class="card" id="stu"><h2>Student login</h2>
<p style="margin:0 0 10px;color:var(--mute)">Students sign in here to check their attendance.</p>
<button id="sgo">Student login</button>
<div id="slf" hidden style="margin-top:12px">
<div class="row" id="sli"><div><label for="se">Student name</label><input id="se" type="text" maxlength="60" autocomplete="off" placeholder="Aman Sharma"></div><div><label for="spw">Password (your scholar no.)</label><input id="spw" type="text" autocomplete="off" placeholder="26U010126"></div><div style="flex:0"><button id="sin">Sign in</button></div></div>
</div>
<div class="msg" id="smsg"></div><div id="sres"></div></section>
<section class="card" id="prof"><h2>Professor login</h2>
<p style="margin:0 0 10px;color:var(--mute)">Professors sign in here to take attendance and edit classes.</p>
<button id="pgo">Professor login / Create account</button>
<div id="lf" hidden style="margin-top:12px"><div class="row" style="margin-bottom:12px;gap:8px"><button type="button" class="ghost" id="tLogin" style="flex:1">Login</button><button type="button" class="ghost" id="tCreate" style="flex:1">Create an account</button></div><div class="row"><div><label for="pe">Email</label><input id="pe" type="email" autocomplete="username" placeholder="you@college.edu"></div><div><label for="pw">Password</label><input id="pw" type="password" autocomplete="current-password"></div><div id="cfw" hidden><label for="pw2">Confirm password</label><input id="pw2" type="password" autocomplete="new-password"></div><div style="flex:0"><button id="pin">Login</button></div></div><div style="font-size:13px;color:var(--mute);margin-top:6px" id="lh"></div></div>
<div class="msg" id="pm"></div></section>
<section class="feat">
<div class="card"><h3>Absent numbers only</h3><p>Enter who is missing, like 26U010126, 26U010130. Everyone else is marked present.</p></div>
<div class="card"><h3>Instant percentages</h3><p>See each student’s present days, absent days and attendance %, colour-coded.</p></div>
<div class="card"><h3>Many classes</h3><p>Give each class its own name, student list and records, and switch between them.</p></div>
<div class="card"><h3>Download reports</h3><p>Export the full report as a CSV file for sharing or printing.</p></div>
</section>
<section class="card"><h2>How it works</h2>
<ol class="steps"><li><div><b>Set up your class</b><br><span style="color:var(--mute)">Add the class name and the list of students with their scholar numbers.</span></div></li>
<li><div><b>Enter the absent numbers</b><br><span style="color:var(--mute)">Pick the date, type the absent scholar numbers and save.</span></div></li>
<li><div><b>Read the report</b><br><span style="color:var(--mute)">Check attendance percentages and spot students below 75%.</span></div></li></ol></section>
<section class="card"><h2>Coming soon <span class="tag">planned</span></h2><p style="margin:0;color:var(--mute)">Students log in with their name and scan a QR code to mark their own attendance, with each code valid for only 5 seconds.</p></section>
<p style="text-align:center;color:var(--mute);font-size:13px">Professors can edit attendance. Students can view it but cannot change anything.</p>
</div>

<main id="app" hidden>
<div><a class="back" href="#home">← Home</a><h1>Attendance Tracker</h1><div id="cname" style="color:var(--mute);font-size:18px;font-weight:600"></div><span class="role" id="role"></span></div>

<section class="card">
<div class="row"><div style="flex:2"><label for="cls">Select class</label><select id="cls"></select></div><div class="pro" style="flex:0;display:flex;gap:8px"><button id="newC">+ New class</button><button class="ghost" id="delC">Delete class</button></div></div>
</section>

<section class="card pro">
<h2>1. Class setup</h2>
<div class="row"><div style="flex:2"><label for="cn">Class name</label><input id="cn" type="text" maxlength="60" placeholder="e.g. Class 10-A"></div><div style="flex:0"><button id="setN">Save name</button></div></div>
<label for="names" style="margin-top:10px">Students: one per line, scholar no. then name, like “26U010126 Aman Sharma”</label>
<textarea id="names" rows="6" placeholder="26U010126 Aman Sharma&#10;26U010127 Riya Verma"></textarea>
<button id="setNames" style="margin-top:8px">Save students</button>
</section>

<section class="card pro">
<h2>2. Take today’s attendance</h2>
<div class="row">
<div><label for="date">Date</label><input id="date" type="date"></div>
<div style="flex:2"><label for="abs">Absent scholar numbers (e.g. 26U010126, 26U010130-26U010135). Leave empty if all present.</label><input id="abs" type="text" inputmode="text" placeholder="26U010126, 26U010130"></div>
<div style="flex:0"><button id="save">Save day</button></div>
</div>
<div class="msg" id="msg"></div>
</section>

<section class="card">
<h2>3. Attendance report</h2>
<div class="stats" id="stats"></div>
<div class="row" style="margin:12px 0 6px">
<div><label for="q">Find a scholar number or name</label><input id="q" type="text"></div>
<div style="flex:0"><button class="ghost" id="csv">Download CSV</button></div>
</div>
<div class="scroll"><table><thead><tr><th>Scholar no.</th><th>Name</th><th>Present</th><th>Absent</th><th>%</th><th></th></tr></thead><tbody id="rows"></tbody></table></div>
</section>

<section class="card">
<h2>Days recorded</h2>
<div id="days"></div>
</section>
</main>

<script>
const KEY="attendance_v1";
const blank=()=>({className:"",names:{},emails:{},days:{}});
const lineOf=(S,r)=>r+(S.names[r]?" "+S.names[r]:"")+((S.emails||{})[r]?" "+S.emails[r]:"");
const fix=o=>{if(!o.ids){const n=+o.n||0;o.ids=Array.from({length:n},(_,i)=>String(i+1));o.names=Object.fromEntries(Object.entries(o.names||{}).map(([k,v])=>[String(k),v]));Object.keys(o.days||{}).forEach(d=>o.days[d]=o.days[d].map(String))}return o};
const mk=x=>fix(Object.assign(blank(),x));
let ALL={current:"c1",classes:{c1:blank()}};
try{const r=localStorage.getItem(KEY);if(r){const p=JSON.parse(r);if(p&&p.classes&&p.classes[p.current])ALL=p;else if(p&&p.days)ALL={current:"c1",classes:{c1:p}}}}catch(e){}
let S=mk(ALL.classes[ALL.current]);ALL.classes[ALL.current]=S;
const $=id=>document.getElementById(id);
let RO=false,DOC=null,sent="",READY=false,AUTHED=false,AUTH=null,AUTHDOC=null;
try{AUTH=JSON.parse(localStorage.getItem("attendance_auth")||"null")}catch(e){}
const hx=async s=>[...new Uint8Array(await crypto.subtle.digest("SHA-256",new TextEncoder().encode(s)))].map(b=>b.toString(16).padStart(2,"0")).join("");
function persist(){if(RO)return;try{ALL.classes[ALL.current]=S;const j=JSON.stringify(ALL);try{localStorage.setItem(KEY,j)}catch(e){}if(DOC){sent=j;DOC.set({json:j}).catch(()=>say("Could not save to the shared record.",1))}}catch(e){say("Could not save.",1)}}
function say(t,bad){const m=$("msg");m.textContent=t;m.className="msg "+(bad?"err":"ok")}
function today(){const d=new Date();return d.getFullYear()+"-"+String(d.getMonth()+1).padStart(2,"0")+"-"+String(d.getDate()).padStart(2,"0")}
function parse(txt){
  const out=new Set(),bad=[],ids=S.ids;
  txt.split(/[\s,;]+/).filter(Boolean).forEach(tok=>{
    const m=tok.toUpperCase().match(/^([A-Z0-9]+)(?:-([A-Z0-9]+))?$/);
    if(!m){bad.push(tok);return}
    const a=ids.indexOf(m[1]),b=m[2]?ids.indexOf(m[2]):a;
    if(a<0||b<0){bad.push(tok);return}
    for(let i=Math.min(a,b);i<=Math.max(a,b);i++)out.add(ids[i])
  });
  return{list:ids.filter(x=>out.has(x)),bad:[...new Set(bad)]}
}
function render(){
  $("cname").textContent=S.className||"";document.title=S.className?S.className+" – Attendance":"Attendance Tracker";const dates=Object.keys(S.days).sort(),total=dates.length,q=$("q").value.trim().toLowerCase();
  const absCount={};dates.forEach(d=>S.days[d].forEach(r=>absCount[r]=(absCount[r]||0)+1));
  let sum=0;const data=[];
  for(const r of S.ids){
    const a=absCount[r]||0,p=total-a,pct=total?p/total*100:0;sum+=pct;
    data.push({r,name:S.names[r]||"",a,p,pct})
  }
  const avg=total&&S.ids.length?sum/S.ids.length:0,low=data.filter(x=>total&&x.pct<75).length;
  $("stats").innerHTML=`<div class="stat"><b>${S.ids.length}</b><span>Students</span></div><div class="stat"><b>${total}</b><span>Days recorded</span></div><div class="stat"><b>${avg.toFixed(1)}%</b><span>Class average</span></div><div class="stat"><b>${low}</b><span>Below 75%</span></div>`;
  const cls=p=>p>=75?"good":p>=60?"warn":"bad",col=p=>p>=75?"var(--good)":p>=60?"var(--warn)":"var(--bad)";
  $("rows").innerHTML=data.filter(x=>!q||x.r.toLowerCase().includes(q)||x.name.toLowerCase().includes(q)).map(x=>
    `<tr><td>${x.r}</td><td>${esc(x.name)||"–"}</td><td>${x.p}</td><td>${x.a}</td><td class="${cls(x.pct)}"><b>${total?x.pct.toFixed(1)+"%":"–"}</b></td><td><div class="bar"><i style="width:${x.pct}%;background:${col(x.pct)}"></i></div></td></tr>`).join("");
  $("days").innerHTML=total?dates.slice().reverse().map(d=>{
    const a=S.days[d];
    return `<div style="padding:8px 0;border-bottom:1px solid var(--line)"><b>${d}</b> · ${S.ids.length-a.length} present, ${a.length} absent <button class="ghost pro" style="padding:2px 8px;margin-left:6px" data-edit="${d}">Edit</button> <button class="ghost pro" style="padding:2px 8px" data-del="${d}">Delete</button><div>${a.length?a.map(r=>`<span class="chip">${r}</span>`).join(""):"<span style='color:var(--mute);font-size:13px'>No absentees</span>"}</div></div>`}).join(""):"<span style='color:var(--mute)'>No days yet.</span>";
}
function esc(s){return s.replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]))}
$("setN").onclick=()=>{S.className=$("cn").value.trim();persist();fillClasses();render();say("Class name saved.")};
$("setNames").onclick=()=>{const ids=[],nm={},em={},bad=[];
 $("names").value.split("\n").forEach(l=>{l=l.trim();if(!l)return;const m=l.match(/^([A-Za-z0-9]+)(?:[\s.,:-]+(.+))?$/);if(!m||!/\d/.test(m[1])){bad.push(l);return}const id=m[1].toUpperCase();if(ids.includes(id))return;ids.push(id);if(m[2]){const t=m[2].trim().split(/\s+/),e=t.find(x=>x.includes("@"));if(e)em[id]=e.toLowerCase();const n=t.filter(x=>x!==e).join(" ");if(n)nm[id]=n}});
 if(bad.length){say("Each line needs a scholar number first. Not valid: "+bad.slice(0,3).join(" | "),1);return}
 if(!ids.length){say("Add at least one student.",1);return}
 const k=new Set(ids);S.ids=ids;S.names=nm;S.emails=em;Object.keys(S.days).forEach(d=>S.days[d]=S.days[d].filter(r=>k.has(r)));persist();render();say("Saved "+ids.length+" students.")};
$("save").onclick=()=>{
  const d=$("date").value;if(!d){say("Pick a date.",1);return}
  const {list,bad}=parse($("abs").value);
  if(!S.ids.length){say("Add students in step 1 first.",1);return}
  if(bad.length){say("Not valid scholar numbers: "+bad.join(", "),1);return}
  const had=S.days[d]!==undefined;S.days[d]=list;persist();render();
  say((had?"Updated ":"Saved ")+d+": "+(S.ids.length-list.length)+" present, "+list.length+" absent.");$("abs").value=""};
$("days").onclick=e=>{
  const ed=e.target.dataset.edit,dl=e.target.dataset.del;
  if(ed){$("date").value=ed;$("abs").value=S.days[ed].join(", ");window.scrollTo({top:0,behavior:"smooth"})}
  if(dl){const b=e.target;if(b.dataset.armed){delete S.days[dl];persist();render()}else{b.dataset.armed="1";b.textContent="Sure?";setTimeout(()=>{b.dataset.armed="";b.textContent="Delete"},3000)}}};
$("q").oninput=render;
$("csv").onclick=()=>{
  const dates=Object.keys(S.days).sort(),total=dates.length;
  let c="Scholar No,Name,Present,Absent,Percentage\n";
  for(const r of S.ids){const a=dates.filter(d=>S.days[d].includes(r)).length;
    c+=`${r},"${(S.names[r]||"").replace(/"/g,'""')}",${total-a},${a},${total?((total-a)/total*100).toFixed(1):0}\n`}
  const fn=(S.className?S.className.replace(/[^\w-]+/g,"_")+"_":"")+"attendance.csv";
  (async()=>{try{const dl=window.claude&&await claude.use("downloads");if(dl){await dl.save({filename:fn,data:c});return}}catch(e){return}
  const b=new Blob([c],{type:"text/csv"}),u=URL.createObjectURL(b),a=document.createElement("a");a.href=u;a.download=fn;document.body.appendChild(a);a.click();a.remove();URL.revokeObjectURL(u)})()};
$("date").value=today();$("cn").value=S.className||"";
$("names").value=S.ids.map(r=>lineOf(S,r)).join("\n");
function fillSc(){if(!$("sc"))return;const sc=$("sc"),v=sc.value;sc.innerHTML=Object.keys(ALL.classes).map(id=>`<option value="${id}">${esc(ALL.classes[id].className||"Untitled class")}</option>`).join("");if(v&&ALL.classes[v])sc.value=v}
function fillClasses(){fillSc();$("cls").innerHTML=Object.keys(ALL.classes).map(id=>`<option value="${id}"${id===ALL.current?" selected":""}>${esc(ALL.classes[id].className||"Untitled class")}</option>`).join("")}
function syncUI(){$("cn").value=S.className||"";$("names").value=S.ids.map(r=>lineOf(S,r)).join("\n");$("q").value="";$("abs").value="";say("");fillClasses();render()}
function switchTo(id){ALL.classes[ALL.current]=S;ALL.current=id;S=mk(ALL.classes[id]);ALL.classes[id]=S;persist();syncUI()}
$("cls").onchange=e=>switchTo(e.target.value);
$("newC").onclick=()=>{const id="c"+Date.now();ALL.classes[ALL.current]=S;ALL.classes[id]=mk({className:"New class"});switchTo(id);$("cn").focus();$("cn").select();say("New class created. Set its name, then add its students.")};
$("delC").onclick=e=>{const b=e.target;if(Object.keys(ALL.classes).length<2){say("You need at least one class.",1);return}
 if(b.dataset.armed){delete ALL.classes[ALL.current];const nx=Object.keys(ALL.classes)[0];ALL.current=nx;S=mk(ALL.classes[nx]);ALL.classes[nx]=S;persist();b.dataset.armed="";b.textContent="Delete class";syncUI()}
 else{b.dataset.armed="1";b.textContent="Sure? Deletes all its data";setTimeout(()=>{b.dataset.armed="";b.textContent="Delete class"},3000)}};
function route(){const t=location.hash==="#tracker"&&READY&&!RO&&AUTHED;$("home").hidden=t;$("app").hidden=!t;window.scrollTo(0,0)}
addEventListener("hashchange",route);route();
fillClasses();render();
let SDB=null;
const bad=t=>{const m=$("smsg");m.textContent=t;m.className="msg err"};
const normN=t=>String(t||"").trim().toLowerCase().replace(/\s+/g," "),okE=e=>/^\S+@\S+\.\S+$/.test(e);
async function getStu(e){const k=await hx("stu:"+e);let rec=null;try{rec=JSON.parse(localStorage.getItem("stu_"+k)||"null")}catch(x){}
 if(SDB){try{const d=await SDB.doc("students/"+k).get();if(d.exists&&d.data().json)rec=JSON.parse(d.data().json)}catch(x){}}return{k,rec}}
function showAtt(cid,r){const m=$("smsg"),o=$("sres");o.innerHTML="";m.textContent="";m.className="msg";
 const c0=ALL.classes[cid];if(!c0){bad("Your class could not be found. Ask your professor.");return}const c=mk(c0);if(!c.ids.includes(r)){bad("Scholar number not found in this class.");return}
 const dates=Object.keys(c.days||{}).sort(),total=dates.length,absd=dates.filter(d=>c.days[d].includes(r)),a=absd.length,p=total-a,pct=total?p/total*100:0,cl=pct>=75?"good":pct>=60?"warn":"bad";
 o.innerHTML=`<div class="stats" style="margin-top:10px"><div class="stat"><b>${esc((c.names&&c.names[r])||r)}</b><span>${esc(c.className||"Class")} · Scholar no. ${esc(r)}</span></div><div class="stat"><b class="${total?cl:""}">${total?pct.toFixed(1)+"%":"–"}</b><span>Attendance</span></div><div class="stat"><b>${p}</b><span>Days present</span></div><div class="stat"><b>${a}</b><span>Days absent</span></div></div>`+(!total?'<p style="margin:10px 0 0;color:var(--mute)">No attendance recorded yet.</p>':pct<75?'<p class="bad" style="margin:10px 0 0">Your attendance is below 75%.</p>':'')+(a?`<div style="margin-top:8px;font-size:13px;color:var(--mute)">Absent on: ${absd.map(d=>`<span class="chip">${d}</span>`).join("")}</div>`:"")}
$("sgo").onclick=()=>{$("slf").hidden=false;$("se").focus()};
$("sin").onclick=()=>{const n=normN($("se").value),r=$("spw").value.trim().toUpperCase().replace(/\s+/g,"");$("sres").innerHTML="";
 if(!n||!r){bad("Enter your name and your scholar number as the password.");return}
 const hit=Object.keys(ALL.classes).find(id=>{const c=mk(ALL.classes[id]);return c.ids.includes(r)&&normN(c.names&&c.names[r])===n});
 if(!hit){bad("Incorrect name or password.");return}
 showAtt(hit,r)};
$("spw").onkeydown=$("se").onkeydown=e=>{if(e.key==="Enter")$("sin").click()};
$("pgo").onclick=()=>{const m=$("pm");m.className="msg";m.textContent="";
 if(!READY){m.textContent="Checking your access. Please try again in a moment.";return}
 if(RO){m.textContent="This account does not have professor access. Ask the page owner to give you Editor access.";m.className="msg err";return}
 $("lf").hidden=false;loginMode(accts().length?"login":"create");$("pe").focus()};
let MODE="login";
const accts=()=>!AUTH?[]:Array.isArray(AUTH.users)?AUTH.users:(AUTH.email?[AUTH]:[]);
function saveAuth(list){AUTH={users:list};const j=JSON.stringify(AUTH);try{localStorage.setItem("attendance_auth",j)}catch(x){}if(AUTHDOC)AUTHDOC.set({json:j}).catch(()=>{})}
function loginMode(m){if(m)MODE=m;const c=MODE==="create";$("cfw").hidden=!c;$("pin").textContent=c?"Create account":"Login";
 $("pw").autocomplete=c?"new-password":"current-password";
 $("tLogin").style.cssText=c?"flex:1":"flex:1;background:var(--accent);color:#fff;border:0";
 $("tCreate").style.cssText=c?"flex:1;background:var(--accent);color:#fff;border:0":"flex:1";
 $("lh").textContent=c?"Choose an email and a password (6+ characters).":(accts().length?"":"No professor account yet. Tap \u201cCreate an account\u201d first.")}
$("tLogin").onclick=()=>{$("pm").textContent="";loginMode("login")};
$("tCreate").onclick=()=>{$("pm").textContent="";loginMode("create")};
$("pin").onclick=async()=>{const m=$("pm"),e=$("pe").value.trim().toLowerCase(),pw=$("pw").value;m.className="msg err";
 if(!/^\S+@\S+\.\S+$/.test(e)){m.textContent="Enter a valid email.";return}
 if(!pw){m.textContent="Enter your password.";return}
 try{
  const list=accts().slice(),u=list.find(x=>x.email===e);
  if(MODE==="create"){
   if(u){m.textContent="An account with this email already exists. Please login.";return}
   if(pw.length<6){m.textContent="Password must be at least 6 characters.";return}
   if(pw!==$("pw2").value){m.textContent="Passwords do not match.";return}
   const salt=crypto.getRandomValues(new Uint8Array(8)).join("");list.push({email:e,salt,hash:await hx(salt+pw)});saveAuth(list)}
  else{
   if(!u){m.textContent="No account found for this email. Tap \u201cCreate an account\u201d.";return}
   if(u.hash!==await hx(u.salt+pw)){m.textContent="Incorrect email or password.";return}}
 }catch(x){m.textContent="Could not sign in on this browser.";return}
 AUTHED=true;$("pw").value="";$("pw2").value="";m.textContent="";m.className="msg";$("lf").hidden=true;location.hash="#tracker";route()};
$("pw2").onkeydown=$("pw").onkeydown=$("pe").onkeydown=e=>{if(e.key==="Enter")$("pin").click()};
function setRole(){document.body.classList.toggle("ro",RO);$("role").textContent=RO?"Student view · read-only":"Professor view · can edit"}
function applyRemote(j){try{const p=JSON.parse(j);if(!p||!p.classes)return;const cur=RO&&p.classes[ALL.current]?ALL.current:p.current;ALL=p;ALL.current=p.classes[cur]?cur:Object.keys(p.classes)[0];S=mk(ALL.classes[ALL.current]);ALL.classes[ALL.current]=S;syncUI()}catch(e){}}
setRole();
(async()=>{try{
  if(!window.claude)return;
  const [db,user]=await Promise.all([claude.use("db"),claude.use("user")]);
  if(!db)return;
  RO=!((await user?.canEdit())??false);setRole();
  DOC=db.doc("app/state");AUTHDOC=db.doc("app/auth");SDB=db;
  AUTHDOC.onSnapshot(s=>{if(s.exists&&s.data().json){try{AUTH=JSON.parse(s.data().json);loginMode(MODE)}catch(x){}}},()=>{});
  const t=setTimeout(()=>say("Shared attendance can't be reached yet.",1),10000);
  DOC.onSnapshot(s=>{clearTimeout(t);if(!s.exists){if(RO)say("No attendance has been published yet.");return}const j=s.data().json;if(j&&j!==sent)applyRemote(j)},()=>{clearTimeout(t);say("Could not load shared attendance.",1)});
}catch(e){}finally{READY=true;route()}})();
</script>
</body>
</html>
