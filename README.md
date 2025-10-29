<!doctype html>
<html lang="ur" dir="rtl">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>DownGame25 - (Example Legal Template)</title>
<style>
  /* Simple modern RTL-friendly styling */
  :root{
    --bg:#0f1724;
    --card:#0b1220;
    --accent:#1d4ed8;
    --muted:#94a3b8;
    --text:#e6eef8;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    font-family: "Segoe UI", Roboto, "Noto Naskh Arabic", sans-serif;
    background:linear-gradient(180deg,#071023 0%, #061428 100%);
    color:var(--text);
    -webkit-font-smoothing:antialiased;
    direction:rtl;
  }
  header{
    padding:18px 20px;
    display:flex;
    gap:12px;
    align-items:center;
    justify-content:space-between;
    border-bottom:1px solid rgba(255,255,255,0.02);
    position:sticky; top:0; backdrop-filter: blur(6px);
  }
  .brand{
    display:flex; gap:12px; align-items:center;
  }
  .logo{
    width:42px;height:42px;border-radius:8px;background:linear-gradient(135deg,var(--accent),#06b6d4);
    display:flex;align-items:center;justify-content:center;font-weight:700;color:white;
  }
  .title{font-size:16px;font-weight:700}
  .subtitle{font-size:12px;color:var(--muted);margin-top:2px}
  .search{
    display:flex;gap:8px;align-items:center;
  }
  .search input{
    padding:8px 12px;border-radius:10px;border:0;background:#081226;color:var(--text);
    min-width:180px;outline:none;
  }
  main{display:flex;gap:20px;padding:18px;max-width:1100px;margin:18px auto;}
  .content{flex:1}
  .sidebar{width:300px}
  .card{background:linear-gradient(180deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01)); padding:14px;border-radius:12px;margin-bottom:16px;border:1px solid rgba(255,255,255,0.03);}
  .post{
    display:flex;gap:12px;align-items:flex-start;padding:12px;border-radius:10px;border:1px solid rgba(255,255,255,0.02);
    margin-bottom:12px;background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);
  }
  .thumb{
    width:110px;height:72px;border-radius:8px;background:#071a2b;flex-shrink:0;display:block;object-fit:cover;
  }
  .post h3{margin:0;font-size:15px}
  .meta{color:var(--muted);font-size:12px;margin-top:6px}
  .desc{color:var(--muted);font-size:13px;margin-top:8px}
  .actions{margin-top:10px;display:flex;gap:8px;flex-wrap:wrap}
  .btn{
    padding:8px 12px;border-radius:8px;border:0;background:var(--accent);color:white;font-weight:600;text-decoration:none;
  }
  .btn.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--text)}
  .tag{display:inline-block;background:#071227;padding:6px 8px;border-radius:8px;font-size:12px;color:var(--muted);margin-left:6px}
  /* responsive */
  @media(max-width:900px){
    main{flex-direction:column;padding:12px}
    .sidebar{width:100%}
    .thumb{width:90px;height:60px}
  }
  footer{padding:18px;text-align:center;color:var(--muted);font-size:13px}
  /* simple pagination */
  .pagination{display:flex;gap:8px;justify-content:center;margin-top:14px}
</style>
</head>
<body>

<header>
  <div class="brand">
    <div class="logo">DG</div>
    <div>
      <div class="title">DownGame25 (Example)</div>
      <div class="subtitle">قانونی اور محفوظ ڈاؤنلوڈز کے لیے مثال</div>
    </div>
  </div>

  <div class="search">
    <input id="q" placeholder="تلاش کریں — کھیل کا نام یا پوسٹ لکھیں..." />
    <button class="btn" onclick="doSearch()">تلاش</button>
  </div>
</header>

<main>
  <section class="content">
    <div id="posts"></div>

    <div class="card">
      <div style="display:flex;align-items:center;justify-content:space-between">
        <div style="font-weight:700">مزید صفحات</div>
      </div>
      <div class="pagination">
        <button class="btn secondary" onclick="prevPage()">پچھلا</button>
        <button class="btn secondary" onclick="nextPage()">اگلا</button>
      </div>
    </div>
  </section>

  <aside class="sidebar">
    <div class="card">
      <div style="font-weight:700">کیٹیگریز</div>
      <div style="margin-top:10px">
        <div class="tag">Action</div>
        <div class="tag">RPG</div>
        <div class="tag">Mobile</div>
        <div class="tag">PC</div>
      </div>
    </div>

    <div class="card">
      <div style="font-weight:700">معتبر لنکس</div>
      <ul style="padding-left:12px;color:var(--muted);margin-top:8px">
        <li><a class="btn secondary" style="display:inline-block;text-decoration:none" href="https://store.steampowered.com/" target="_blank">Steam</a></li>
        <li style="margin-top:8px"><a class="btn secondary" style="display:inline-block;text-decoration:none" href="https://www.epicgames.com/" target="_blank">Epic Games</a></li>
        <li style="margin-top:8px"><a class="btn secondary" style="display:inline-block;text-decoration:none" href="https://play.google.com/store" target="_blank">Google Play</a></li>
      </ul>
    </div>
  </aside>
</main>

<footer>© <span id="year"></span> DownGame25 — قانونی لنکس اور ریویوز</footer>

<script>
/* Simple demo: client-side posts. Replace with server or Blogger posts in real use. */
/* Important: never include pirated or illegal download links. Use official stores. */

const POSTS = [
  {
    id:1,
    title:"GTA V — ریویو اور قانونی خریداری کے لنکس",
    desc:"GTA V کے بارے میں مختصر تعارف، سسٹم رییکوائرمنٹس اور قانونی خریداری کے لنکس۔",
    thumb:"https://via.placeholder.com/220x140.png?text=GTA+V",
    date:"2025-10-01",
    tags:["Action","PC"],
    store:"https://store.steampowered.com/app/271590/Grand_Theft_Auto_V/"
  },
  {
    id:2,
    title:"Top Mobile Action Games 2025",
    desc:"موبائل کے لیے بہترین ایکشن گیمز کی لسٹ اور Google Play کے لنکس۔",
    thumb:"https://via.placeholder.com/220x140.png?text=Mobile+Action",
    date:"2025-09-15",
    tags:["Mobile"],
    store:"https://play.google.com/store/apps"
  },
  {
    id:3,
    title:"Cyberpunk 2077 — System Requirements & Where to Buy",
    desc:"Cyberpunk کے متعلق مفید معلومات اور Epic/Steam کے حوالہ جات۔",
    thumb:"https://via.placeholder.com/220x140.png?text=Cyberpunk+2077",
    date:"2025-07-20",
    tags:["RPG","PC"],
    store:"https://store.steampowered.com/app/1091500/Cyberpunk_2077/"
  }
];

let page = 0;
const perPage = 5;
const postsEl = document.getElementById('posts');
const yearEl = document.getElementById('year');
yearEl.textContent = new Date().getFullYear();

function renderPosts(list){
  postsEl.innerHTML = "";
  if(list.length===0){
    postsEl.innerHTML = '<div class="card"><div style="color:var(--muted)">کوئی پوسٹ نہیں ملی۔</div></div>';
    return;
  }
  list.forEach(p=>{
    const div = document.createElement('div');
    div.className = 'card';
    div.innerHTML = `
      <div class="post">
        <img class="thumb" src="${p.thumb}" alt="${p.title}" />
        <div style="flex:1">
          <h3>${p.title}</h3>
          <div class="meta">شائع: ${p.date} — <span style="margin-inline-start:6px">${p.tags.map(t=>' <span class="tag">'+t+'</span>').join(' ')}</span></div>
          <div class="desc">${p.desc}</div>
          <div class="actions">
            <a class="btn" href="${p.store}" target="_blank" rel="noopener">خریدیں / دیکھیں</a>
            <a class="btn secondary" href="#" onclick="showDetails(${p.id});return false">مزید</a>
          </div>
        </div>
      </div>`;
    postsEl.appendChild(div);
  });
}

function paginate(list){
  const start = page*perPage;
  return list.slice(start, start+perPage);
}

function refresh(){
  renderPosts(paginate(POSTS));
}
refresh();

function nextPage(){ if((page+1)*perPage < POSTS.length){ page++; refresh(); } }
function prevPage(){ if(page>0){ page--; refresh(); } }

function doSearch(){
  const q = document.getElementById('q').value.trim().toLowerCase();
  if(!q){ page = 0; refresh(); return; }
  const filtered = POSTS.filter(p=> (p.title+p.desc+p.tags.join(' ')).toLowerCase().includes(q));
  page = 0;
  renderPosts(filtered);
}

/* modal-like details (simple) */
function showDetails(id){
  const p = POSTS.find(x=>x.id===id);
  if(!p) return;
  const html = `
    <div style="position:fixed;inset:0;background:rgba(0,0,0,0.6);display:flex;align-items:center;justify-content:center;padding:20px;z-index:9999">
      <div style="max-width:700px;background:var(--card);padding:18px;border-radius:12px;color:var(--text);">
        <div style="display:flex;justify-content:space-between;align-items:center">
          <h2 style="margin:0">${p.title}</h2>
          <button style="background:transparent;color:var(--muted);border:0;font-size:18px" onclick="document.getElementById('modal').remove()">×</button>
        </div>
        <p style="color:var(--muted)">${p.desc}</p>
        <p style="color:var(--muted)">شائع: ${p.date}</p>
        <p><a class="btn" href="${p.store}" target="_blank" rel="noopener">سرکاری صفحہ</a></p>
      </div>
    </div>
  `;
  const container = document.createElement('div');
  container.id = 'modal';
  container.innerHTML = html;
  document.body.appendChild(container);
  container.addEventListener('click', (e)=>{ if(e.target===container) container.remove(); });
}

/* Note: to convert this template to Blogger, replace POSTS with Blogger loop or fetch posts via RSS/JSON */
</script>

</body>
</html>
