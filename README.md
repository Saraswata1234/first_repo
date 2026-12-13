<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>CuraCare • Pharmacy Management</title>
<meta name="claude:search" content="A pharmacy management dashboard for tracking medicine stock. You can add medicines, sell or restock units, search and filter inventory, and see low-stock and expiry alerts. Light teal design with a sidebar, similar to a library management system but for medicines.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
--bg:#f1f8f6;--card:#fff;--ink:#12302c;--muted:#5d7a75;--line:#d5e6e2;--brand:#0f9d8a;--brand-d:#0a7566;--warn:#d98a00;--bad:#d64545;--ok:#1f9d55;--side:#0d3b36;--sideink:#d9f2ee}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b1c1a;--card:#122826;--ink:#e3f4f1;--muted:#8fb3ad;--line:#22403c;--brand:#2dc4af;--brand-d:#1fa592;--side:#071513;--sideink:#bfe6df}}
:root[data-theme="dark"]{--bg:#0b1c1a;--card:#122826;--ink:#e3f4f1;--muted:#8fb3ad;--line:#22403c;--brand:#2dc4af;--brand-d:#1fa592;--side:#071513;--sideink:#bfe6df}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:'Segoe UI',system-ui,-apple-system,Arial,sans-serif;display:flex;min-height:100vh}
aside{width:230px;background:var(--side);color:var(--sideink);padding:24px 18px;flex-shrink:0}
.logo{font-size:22px;font-weight:700;color:#fff;display:flex;align-items:center;gap:8px;margin-bottom:6px}
.logo i{background:var(--brand);width:30px;height:30px;border-radius:8px;display:grid;place-items:center;font-style:normal;color:#fff}
aside small{opacity:.7;display:block;margin-bottom:28px}
aside a{display:block;padding:10px 12px;border-radius:8px;color:var(--sideink);text-decoration:none;margin-bottom:4px;font-size:14px}
aside a.on,aside a:hover{background:rgba(255,255,255,.1);color:#fff}
main{flex:1;padding:28px;min-width:0}
h1{margin:0 0 4px;font-size:26px}
.sub{color:var(--muted);margin:0 0 22px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));gap:14px;margin-bottom:22px}
.stat{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;border-top:4px solid var(--brand)}
.stat.w{border-top-color:var(--warn)}.stat.b{border-top-color:var(--bad)}
.stat span{font-size:12px;color:var(--muted);letter-spacing:.05em}
.stat b{display:block;font-size:30px;margin:4px 0}
.stat em{font-style:normal;font-size:12px;color:var(--muted)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:18px;margin-bottom:22px}
.card h2{margin:0 0 14px;font-size:18px}
.bar{display:flex;gap:10px;flex-wrap:wrap;margin-bottom:12px}
input,select{padding:10px 12px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink);font:inherit;min-width:0}
.bar input{flex:1;min-width:160px}
button{padding:9px 14px;border:0;border-radius:8px;background:var(--brand);color:#fff;font:inherit;cursor:pointer}
button:hover{background:var(--brand-d)}
button.g{background:transparent;color:var(--ink);border:1px solid var(--line)}
button.s{padding:6px 10px;font-size:13px;margin-right:4px}
button.d{background:var(--bad)}
.wrap{overflow-x:auto}
table{width:100%;border-collapse:collapse;font-size:14px}
th{text-align:left;color:var(--muted);font-size:12px;letter-spacing:.05em;padding:8px;border-bottom:2px solid var(--line)}
td{padding:10px 8px;border-bottom:1px solid var(--line);white-space:nowrap}
.tag{padding:3px 10px;border-radius:99px;font-size:12px;font-weight:600}
.t-ok{background:#d7f3e2;color:#14663a}.t-low{background:#fdeccc;color:#8a5700}.t-out{background:#fbdcdc;color:#982a2a}.t-exp{background:#e9dcfb;color:#5a2a98}
.form{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
#log{list-style:none;margin:0;padding:0;max-height:200px;overflow:auto}
#log li{padding:8px 0;border-bottom:1px solid var(--line);font-size:14px}
#log time{color:var(--muted);font-size:12px;margin-right:8px}
.empty{text-align:center;color:var(--muted);padding:20px}
@media(max-width:760px){body{flex-direction:column}aside{width:100%;padding:14px}aside small{margin-bottom:10px}aside a{display:inline-block}main{padding:16px}}
</style>
</head>
<body>
<aside>
  <div class="logo"><i>+</i>CuraCare</div>
  <small>Pharmacy Management</small>
  <a href="#" class="on">Dashboard</a>
  <a href="#inventory">Inventory</a>
  <a href="#add">Add Medicine</a>
  <a href="#activity">Activity</a>
</aside>
<main>
  <h1>Pharmacy Dashboard</h1>
  <p class="sub">Track medicine stock, sales and expiry dates in one place.</p>

  <div class="stats">
    <div class="stat"><span>TOTAL MEDICINES</span><b id="s1">0</b><em>Registered items</em></div>
    <div class="stat"><span>UNITS IN STOCK</span><b id="s2">0</b><em>Total units on shelf</em></div>
    <div class="stat w"><span>LOW STOCK</span><b id="s3">0</b><em>10 units or fewer</em></div>
    <div class="stat b"><span>EXPIRED</span><b id="s4">0</b><em>Remove from sale</em></div>
  </div>

  <section class="card" id="inventory">
    <h2>Medicine Inventory</h2>
    <div class="bar">
      <input id="q" placeholder="Search name, category or batch...">
      <select id="f"><option value="all">All statuses</option><option value="ok">In stock</option><option value="low">Low stock</option><option value="out">Out of stock</option><option value="exp">Expired</option></select>
      <button class="g" id="reset">Reset</button>
    </div>
    <div class="wrap"><table>
      <thead><tr><th>BATCH</th><th>MEDICINE</th><th>CATEGORY</th><th>PRICE</th><th>EXPIRY</th><th>QTY</th><th>STATUS</th><th>ACTION</th></tr></thead>
      <tbody id="rows"></tbody>
    </table></div>
  </section>

  <section class="card" id="add">
    <h2>Add a Medicine</h2>
    <div class="form">
      <input id="n" placeholder="Medicine name">
      <select id="c"><option>Antibiotic</option><option>Painkiller</option><option>Antacid</option><option>Vitamin</option><option>Cold &amp; Flu</option><option>Other</option></select>
      <input id="b" placeholder="Batch ID">
      <input id="p" type="number" min="0" step="0.01" placeholder="Price (₹)">
      <input id="e" type="date" aria-label="Expiry date">
      <input id="u" type="number" min="0" placeholder="Quantity">
      <button id="addBtn">+ Add Medicine</button>
    </div>
  </section>

  <section class="card" id="activity">
    <h2>Activity</h2>
    <ul id="log"></ul>
  </section>
</main>

<script>
const today=new Date().toISOString().slice(0,10);
let meds=[
  {b:'B-1001',n:'Paracetamol 500mg',c:'Painkiller',p:12,e:'2027-08-01',q:120},
  {b:'B-1002',n:'Amoxicillin 250mg',c:'Antibiotic',p:45,e:'2027-03-15',q:8},
  {b:'B-1003',n:'Vitamin C 500mg',c:'Vitamin',p:30,e:'2027-11-20',q:60},
  {b:'B-1004',n:'Cetirizine 10mg',c:'Cold & Flu',p:18,e:'2026-06-30',q:25},
  {b:'B-1005',n:'Antacid Gel',c:'Antacid',p:55,e:'2027-01-10',q:0}
];
try{const s=localStorage.getItem('curacare');if(s)meds=JSON.parse(s)}catch(e){}
const $=id=>document.getElementById(id);
const logs=[];
function save(){try{localStorage.setItem('curacare',JSON.stringify(meds))}catch(e){}}
function log(t){logs.unshift({t,time:new Date().toLocaleTimeString()});logs.length=Math.min(logs.length,30);$('log').innerHTML=logs.map(l=>'<li><time>'+l.time+'</time>'+l.t+'</li>').join('')}
function status(m){if(m.e<today)return'exp';if(m.q===0)return'out';if(m.q<=10)return'low';return'ok'}
const label={ok:'In stock',low:'Low stock',out:'Out of stock',exp:'Expired'};
const cls={ok:'t-ok',low:'t-low',out:'t-out',exp:'t-exp'};
function esc(s){return String(s).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]))}
function render(){
  $('s1').textContent=meds.length;
  $('s2').textContent=meds.reduce((a,m)=>a+m.q,0);
  $('s3').textContent=meds.filter(m=>status(m)==='low').length;
  $('s4').textContent=meds.filter(m=>status(m)==='exp').length;
  const q=$('q').value.toLowerCase(),f=$('f').value;
  const list=meds.filter(m=>(f==='all'||status(m)===f)&&(m.n+m.c+m.b).toLowerCase().includes(q));
  $('rows').innerHTML=list.length?list.map(m=>{const s=status(m),i=meds.indexOf(m);
    return '<tr><td>'+esc(m.b)+'</td><td><b>'+esc(m.n)+'</b></td><td>'+esc(m.c)+'</td><td>₹'+m.p+'</td><td>'+m.e+'</td><td>'+m.q+'</td><td><span class="tag '+cls[s]+'">'+label[s]+'</span></td><td>'
    +'<button class="s" onclick="sell('+i+')"'+(s==='ok'||s==='low'?'':' disabled style="opacity:.4"')+'>Sell 1</button>'
    +'<button class="s g" onclick="restock('+i+')">+10 Stock</button>'
    +'<button class="s d" onclick="del('+i+')">Delete</button></td></tr>'}).join(''):'<tr><td colspan="8" class="empty">No medicines found.</td></tr>';
}
function sell(i){const m=meds[i];if(m.q>0&&m.e>=today){m.q--;log('Sold 1 unit of '+esc(m.n)+' (₹'+m.p+')');save();render()}}
function restock(i){const m=meds[i];m.q+=10;log('Restocked 10 units of '+esc(m.n));save();render()}
function del(i){log('Removed '+esc(meds[i].n));meds.splice(i,1);save();render()}
$('addBtn').onclick=()=>{
  const n=$('n').value.trim(),b=$('b').value.trim(),e=$('e').value,p=parseFloat($('p').value),u=parseInt($('u').value);
  if(!n||!b||!e||isNaN(p)||isNaN(u)){log('Please fill in all fields to add a medicine.');return}
  if(meds.some(m=>m.b===b)){log('Batch ID '+esc(b)+' already exists.');return}
  meds.push({b,n,c:$('c').value,p,e,q:u});log('Added '+esc(n)+' ('+u+' units)');
  ['n','b','p','e','u'].forEach(k=>$(k).value='');save();render();
};
$('q').oninput=render;$('f').onchange=render;
$('reset').onclick=()=>{$('q').value='';$('f').value='all';render()};
render();log('Dashboard ready.');
</script>
</body>
</html>
