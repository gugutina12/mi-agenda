[Uploading index (1).html…]()
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0f4c5c">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Mi Agenda">
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="icon-180.png">
<link rel="icon" href="icon-192.png">
<title>Mi Agenda</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@600;700&family=Nunito:wght@400;600;700;800&display=swap" rel="stylesheet">
<style>
/* VOICE: cálido y ordenado, una agenda personal de estudiante que se usa todos los días.
   IDEA: una agenda de papel con lomo de color: pestañas, cuadrícula del mes y casillas que se marcan.
   PICTURE: el anillo de progreso del día y la cuadrícula del mes son el dibujo principal.
   COLOUR and TYPE: tapa azul petróleo, papel blanco, acento coral; Sora para títulos, Nunito para texto.
   LAYOUT: banda superior con fecha, pestañas abajo en el celular y arriba en tablet, una columna tranquila. */
:root{color-scheme:light dark;
--bg:light-dark(#ffffff,#0c1a1f);--ink:light-dark(#12262c,#e7f0f2);--mut:light-dark(#5a6f75,#93a8ad);
--band:light-dark(#0f4c5c,#0a3540);--soft:light-dark(#e7f2f4,#132e37);--line:light-dark(#d5e4e7,#24424b);
--card:light-dark(#ffffff,#10262d);--acc:#ff6f59;--ok:#169a6a;--no:#d6405a}
:root[data-theme=light]{color-scheme:light}:root[data-theme=dark]{color-scheme:dark}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 Nunito,system-ui,sans-serif;overflow-x:clip;padding-bottom:84px}
h1,h2,h3{font-family:Sora,Nunito,sans-serif;line-height:1.1;margin:0;text-wrap:balance}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
header{background:var(--band);color:#fff;padding:calc(20px + env(safe-area-inset-top)) max(5vw,16px) 18px}
#sync{cursor:pointer;border:0;color:#fff}
#login{position:fixed;inset:0;z-index:30;background:var(--band);color:#fff;display:none;align-items:center;justify-content:center;padding:24px}
#login.show{display:flex}
#login form{width:100%;max-width:380px;background:var(--bg);color:var(--ink);border-radius:22px;padding:24px}
#login h2{font-size:28px;margin-bottom:4px}
#lerr{color:var(--no);font-weight:700;min-height:1.5em;margin:10px 0 0}
.top{display:flex;justify-content:space-between;align-items:center;gap:8px 12px;flex-wrap:wrap;max-width:1000px;margin:0 auto}
header h1{font-size:30px}
#hoyTxt{opacity:.85;font-weight:600;margin-top:4px}
#sync{font-size:13px;font-weight:700;padding:6px 12px;border-radius:99px;background:rgba(255,255,255,.14);white-space:nowrap}
#sync.err{background:#d6405a}
nav{position:fixed;left:0;right:0;bottom:0;z-index:5;display:grid;grid-template-columns:repeat(5,minmax(0,1fr));background:var(--card);border-top:1px solid var(--line);padding:6px 6px calc(6px + env(safe-area-inset-bottom))}
nav a{display:flex;flex-direction:column;align-items:center;gap:2px;padding:8px 2px;border-radius:12px;color:var(--mut);text-decoration:none;font-weight:700;font-size:12px;min-height:52px;justify-content:center}
nav a svg{width:22px;height:22px}
nav a.on{color:var(--band);background:var(--soft)}
:root[data-theme=dark] nav a.on,:root:not([data-theme=light]) nav a.on{color:light-dark(var(--band),#7fd3e3)}
@media(min-width:760px){body{padding-bottom:30px}nav{position:sticky;top:0;bottom:auto;max-width:none;grid-template-columns:repeat(5,max-content);justify-content:center;gap:6px;border-top:0;border-bottom:1px solid var(--line)}nav a{flex-direction:row;font-size:15px;padding:8px 18px;gap:8px;min-height:44px}}
main{max-width:1000px;margin:0 auto;padding:22px max(4vw,14px)}
section[hidden]{display:none}
.row{display:flex;align-items:center;gap:10px;flex-wrap:wrap}
.sp{flex:1}
.btn{border:0;border-radius:12px;padding:10px 16px;min-height:44px;font-weight:800;background:var(--soft);color:var(--ink)}
.btn.pri{background:var(--acc);color:#fff}
.btn.ghost{background:transparent;border:1.5px solid var(--line)}
.btn.danger{background:var(--no);color:#fff}
.ico{width:44px;height:44px;border-radius:12px;border:1.5px solid var(--line);background:var(--card);font-size:20px;font-weight:800;display:grid;place-items:center;padding:0}
.ico:disabled{opacity:.35;cursor:default}
.card{background:var(--card);border:1.5px solid var(--line);border-radius:18px;padding:18px}
.mut{color:var(--mut)}
.small{font-size:14px}
input,select,textarea{width:100%;font-size:16px;padding:11px 12px;border-radius:12px;border:1.5px solid var(--line);background:var(--bg);min-height:44px}
textarea{min-height:150px;resize:vertical}
label{display:block;font-weight:700;font-size:14px;margin:12px 0 5px}
/* HOY */
.hoyHead{display:grid;grid-template-columns:auto minmax(0,1fr);gap:22px;align-items:center;margin-bottom:18px}
.ring{width:132px;height:132px;position:relative}
.ring svg{width:100%;height:100%;transform:rotate(-90deg)}
.ring b{position:absolute;inset:0;display:grid;place-items:center;font:700 30px Sora,sans-serif}
.ring b small{display:block;font:600 13px Nunito,sans-serif;color:var(--mut);text-align:center;margin-top:-34px}
.hoyHead h2{font-size:clamp(24px,5vw,34px)}
.hl{display:grid;gap:8px}
.hab{display:grid;grid-template-columns:minmax(0,1fr) 52px 52px;gap:8px;align-items:center;padding:8px 8px 8px 16px;border:1.5px solid var(--line);border-radius:16px;background:var(--card)}
.hab.ok{border-color:var(--ok);background:light-dark(#e9f7f1,#0f2e25)}
.hab.no{border-color:var(--no);background:light-dark(#fcecef,#331820)}
.hab span{font-weight:700}
.mk{height:48px;border-radius:12px;border:1.5px solid var(--line);background:var(--bg);font-size:22px;font-weight:800;color:var(--mut)}
.mk.y.on{background:var(--ok);border-color:var(--ok);color:#fff}
.mk.n.on{background:var(--no);border-color:var(--no);color:#fff}
.todayEv{margin:0 0 16px;padding:12px 14px;border-radius:14px;background:var(--soft);font-weight:600}
.edit{display:grid;grid-template-columns:minmax(0,1fr) 44px 44px 44px;gap:6px;align-items:center}
/* CALENDARIO */
.calHead{display:flex;align-items:center;gap:8px;margin-bottom:12px}
.calHead h2{font-size:clamp(24px,5vw,34px);flex:1;text-transform:capitalize}
.calHead select{width:auto}
.grid{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:5px}
.wd{text-align:center;font-size:13px;font-weight:800;color:var(--mut);padding:4px 0}
.cd{aspect-ratio:1/1.05;border:1.5px solid var(--line);border-radius:12px;background:var(--card);display:flex;flex-direction:column;align-items:center;justify-content:space-between;padding:6px 2px;min-height:44px}
.cd.empty{border:0;background:none}
.cd .n{font-weight:800;font-size:16px}
.cd.we .n{color:var(--mut)}
.cd.fer .n{color:var(--no)}
.cd.today{border-color:var(--acc);border-width:2.5px}
.cd.sel{background:var(--band);border-color:var(--band);color:#fff}
.cd.sel .n{color:#fff}
.dots{display:flex;gap:3px;min-height:8px;flex-wrap:wrap;justify-content:center}
.dots i{width:8px;height:8px;border-radius:50%}
.calWrap{display:grid;gap:18px;grid-template-columns:minmax(0,1fr)}
@media(min-width:860px){.calWrap{grid-template-columns:minmax(0,1.35fr) minmax(0,1fr)}}
.ev{display:grid;grid-template-columns:6px minmax(0,1fr) auto;gap:12px;align-items:center;padding:10px 0;border-bottom:1px solid var(--line)}
.ev:last-child{border-bottom:0}
.ev .bar{align-self:stretch;border-radius:4px}
.ev b{display:block}
.ev .when{font-weight:800;white-space:nowrap;font-size:14px;color:var(--mut)}
.ev button.lnk{border:0;background:none;padding:0;text-align:left;width:100%}
.legend{display:flex;flex-wrap:wrap;gap:6px 14px;font-size:13px;color:var(--mut);margin-top:12px}
.legend i{display:inline-block;width:10px;height:10px;border-radius:50%;margin-right:5px;vertical-align:-1px}
/* NOTAS */
.chips{display:flex;gap:6px;overflow-x:auto;padding-bottom:4px;margin:12px 0}
.chip{flex:none;border:1.5px solid var(--line);background:var(--card);border-radius:99px;padding:8px 14px;font-weight:700;min-height:40px}
.chip.on{background:var(--band);border-color:var(--band);color:#fff}
.notes{display:grid;gap:12px;grid-template-columns:repeat(auto-fill,minmax(min(100%,240px),1fr))}
.note{text-align:left;border:1.5px solid var(--line);background:var(--card);border-radius:16px;padding:16px;display:flex;flex-direction:column;gap:6px;min-height:130px}
.note h3{font-size:18px}
.note p{margin:0;color:var(--mut);display:-webkit-box;-webkit-line-clamp:4;-webkit-box-orient:vertical;overflow:hidden;white-space:pre-line}
.tag{font-size:12px;font-weight:800;color:var(--band);background:var(--soft);border-radius:99px;padding:3px 10px;align-self:flex-start}
:root:not([data-theme=light]) .tag{color:light-dark(var(--band),#7fd3e3)}
.empty-st{padding:30px 16px;text-align:center;color:var(--mut);border:2px dashed var(--line);border-radius:18px}
.ramo{margin-top:16px}
.rh{display:grid;grid-template-columns:minmax(0,1fr) auto 44px;gap:10px;align-items:center}
.rh input{font:700 19px Sora,Nunito,sans-serif;border-color:transparent;background:transparent;padding-left:4px}
.rh input:hover,.rh input:focus{border-color:var(--line)}
.avg{font:700 26px Sora,sans-serif;padding:6px 14px;border-radius:14px;background:var(--soft);white-space:nowrap}
.avg.ok{background:light-dark(#dff4ea,#0f3a2a);color:var(--ok)}.avg.bad{background:light-dark(#fbe3e8,#3a1620);color:var(--no)}
.er{display:grid;grid-template-columns:minmax(0,1fr) 70px 78px 44px;gap:6px;align-items:center;margin-top:6px}
.er.hd{font-size:13px;font-weight:800;color:var(--mut);margin-top:12px}
.er input{padding:9px 10px}
.er input.g{text-align:center;font-weight:800}
.rsum{margin-top:12px;padding:12px 14px;border-radius:12px;background:var(--soft);font-weight:600;font-size:15px}
.rsum .w{color:var(--no)}
.scroll{overflow-x:auto}
.lab{display:block;font-weight:800;font-size:14px;margin:0 0 6px}
.md{display:grid;gap:10px;grid-template-columns:repeat(auto-fit,minmax(min(100%,240px),1fr));margin-top:12px}
.mdc{background:var(--soft);border-radius:14px;padding:12px}
input.num{width:74px;flex:none;text-align:center;font-weight:800}
.nr{display:flex;gap:8px;align-items:center}
.drops{display:flex;flex-wrap:wrap}
.drop{width:36px;height:44px;border:0;background:none;padding:0;color:var(--band);display:grid;place-items:center}
:root:not([data-theme=light]) .drop{color:light-dark(var(--band),#7fd3e3)}
.drop path{fill:none;stroke:currentColor;stroke-width:1.6}.drop.on path{fill:#3fa7d6;stroke:#3fa7d6}
.sub{font:700 16px Sora,Nunito,sans-serif;margin:18px 0 4px}
.pr{display:grid;grid-template-columns:30px minmax(0,1fr);gap:10px;align-items:center;margin-top:6px}
.pn{width:30px;height:30px;border-radius:50%;background:var(--acc);color:#fff;font-weight:800;display:grid;place-items:center}
.tk{display:grid;grid-template-columns:44px minmax(0,1fr) 44px;gap:8px;align-items:center;margin-top:6px}
.tk.done input{text-decoration:line-through;color:var(--mut)}
.chkb{width:44px;height:44px;border-radius:12px;border:1.5px solid var(--line);background:var(--bg);font-size:20px;font-weight:800;color:transparent}
.chkb.on{background:var(--ok);border-color:var(--ok);color:#fff}
.seg{display:inline-flex;background:var(--soft);border-radius:12px;padding:4px;gap:4px;margin:2px 0 6px}
.seg button{border:0;background:none;border-radius:9px;padding:8px 14px;font-weight:800;min-height:40px;color:var(--mut)}
.seg button.on{background:var(--card);color:var(--ink);box-shadow:0 1px 3px rgba(0,0,0,.12)}
.hz{border-collapse:separate;border-spacing:5px;min-width:780px;width:100%}
.hz th{font-size:13px;font-weight:800;color:var(--mut);text-align:left;padding:2px 4px}
.hz thead th.td{color:var(--acc)}
.hz td textarea{min-height:58px;font-size:14px;padding:6px 8px;border-radius:10px;resize:none}
.hz td.td textarea{border-color:var(--acc)}
.hz th .nr input{font-size:14px;padding:6px 8px;width:118px}
.hz th .nr .ico{width:36px;height:36px;font-size:16px}
.mgrid{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(min(100%,300px),1fr));margin-top:14px}
.prow{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:12px;align-items:center;padding:12px 0;border-bottom:1px solid var(--line);width:100%;text-align:left;background:none;border-left:0;border-right:0;border-top:0}
.pdate{background:var(--soft);border-radius:12px;padding:6px 10px;text-align:center;min-width:58px;font-weight:800;line-height:1.1}
.pdate small{display:block;font-size:12px;color:var(--mut);font-weight:700}
.pnota{font:700 20px Sora,sans-serif;white-space:nowrap}
.days.est div{background:var(--band)}
:root:not([data-theme=light]) .days.est div{background:light-dark(var(--band),#3fa7bd)}
.days.est div.fut{background:var(--soft)}
.refl{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(min(100%,260px),1fr));margin-top:10px}
.refl textarea{min-height:96px}
/* RESUMEN */
.kpis{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,190px),1fr));gap:12px;margin:14px 0 20px}
.kpi{border-radius:18px;padding:16px;background:var(--soft)}
.kpi.big{background:var(--band);color:#fff}
.kpi .v{font:700 clamp(32px,7vw,46px)/1 Sora,sans-serif;margin:6px 0}
.kpi .l{font-weight:700;font-size:14px;opacity:.85}
.delta{font-weight:800;font-size:14px;padding:2px 8px;border-radius:99px;white-space:nowrap}
.up{background:light-dark(#dff4ea,#0f3a2a);color:var(--ok)}.dn{background:light-dark(#fbe3e8,#3a1620);color:var(--no)}.eq{background:var(--soft);color:var(--mut)}
.kpi.big .delta{background:rgba(255,255,255,.18);color:#fff}
.bars{display:grid;gap:12px}
.br{display:grid;grid-template-columns:minmax(0,9em) minmax(0,1fr) 4.2em 4.6em;gap:10px;align-items:center}
.br .nm{font-weight:700;font-size:15px}
.trk{position:relative;height:22px;border-radius:8px;background:var(--soft)}
.trk .f{position:absolute;inset:0 auto 0 0;border-radius:8px;background:var(--band)}
:root:not([data-theme=light]) .trk .f{background:light-dark(var(--band),#3fa7bd)}
.trk .p{position:absolute;top:-4px;bottom:-4px;width:3px;border-radius:2px;background:var(--acc)}
.br .pc{font-weight:800;text-align:right;white-space:nowrap}
@media(max-width:560px){.br{grid-template-columns:minmax(0,1fr) 3.6em 4.4em}.br .nm{grid-column:1/-1;margin-bottom:-6px}}
.days{display:flex;align-items:flex-end;gap:2px;height:170px;padding-top:8px;border-bottom:1.5px solid var(--line)}
.days div{flex:1;border-radius:4px 4px 0 0;background:var(--acc);min-height:2px}
.days div.fut{background:var(--soft)}
.daysL{display:flex;gap:2px;font-size:12px;color:var(--mut)}
.daysL span{flex:1;text-align:center}
.keyl{display:flex;gap:16px;flex-wrap:wrap;font-size:13px;color:var(--mut);margin:6px 0 14px}
.keyl i{display:inline-block;width:14px;height:10px;border-radius:3px;margin-right:6px;vertical-align:-1px}
.call{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(min(100%,260px),1fr));margin-top:18px}
/* MODAL */
#ov{position:fixed;inset:0;z-index:20;background:rgba(5,20,25,.55);display:none;align-items:flex-end;justify-content:center;padding:0}
#ov.show{display:flex}
#md{background:var(--bg);width:100%;max-width:560px;max-height:92vh;overflow:auto;border-radius:22px 22px 0 0;padding:22px 20px calc(22px + env(safe-area-inset-bottom))}
@media(min-width:620px){#ov{align-items:center}#md{border-radius:22px}}
#md h2{font-size:24px;margin-bottom:4px}
.chk{display:flex;align-items:center;gap:10px;margin:14px 0;font-weight:700}
.chk input{width:22px;height:22px;min-height:0}
.mb{display:flex;gap:8px;flex-wrap:wrap;margin-top:18px}
.mb .sp{flex:1}
@media(prefers-reduced-motion:no-preference){.ring circle.fg{transition:stroke-dashoffset .5s ease}.trk .f{transition:width .5s ease}}
</style>
</head>
<body>
<header><div class="top"><div><h1>Mi Agenda</h1><div id="hoyTxt"></div></div><button id="sync" type="button" data-act="acct">Cargando…</button></div></header>
<nav>
<a href="#hoy" data-v="hoy"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 12l5 5L20 6"/></svg>Rutina</a>
<a href="#calendario" data-v="calendario"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><rect x="3" y="5" width="18" height="16" rx="3"/><path d="M3 10h18M8 3v4M16 3v4"/></svg>Calendario</a>
<a href="#universidad" data-v="universidad"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M2 9l10-5 10 5-10 5z"/><path d="M6 11v5c3 2.5 9 2.5 12 0v-5M22 9v6"/></svg>Universidad</a>
<a href="#notas" data-v="notas"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M6 3h9l4 4v14H6z"/><path d="M9 12h7M9 16h5"/></svg>Notas</a>
<a href="#resumen" data-v="resumen"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round"><path d="M5 20V11M12 20V5M19 20v-6"/></svg>Resumen</a>
</nav>
<main id="views">
<section id="v-hoy"></section>
<section id="v-calendario" hidden></section>
<section id="v-universidad" hidden></section>
<section id="v-notas" hidden></section>
<section id="v-resumen" hidden></section>
</main>
<div id="login"><form id="fLogin"><h2>Mi Agenda</h2><p class="mut" style="margin:0">Entra con tu correo para ver tus datos en el celular y en la tablet.</p>
<label for="le">Correo</label><input id="le" name="e" type="email" autocomplete="email" required>
<label for="lp">Contraseña (mínimo 6 caracteres)</label><input id="lp" name="p" type="password" autocomplete="current-password" required minlength="6">
<p id="lerr"></p><div class="mb" style="margin-top:8px"><button class="btn pri" style="flex:1" name="go" value="in">Entrar</button><button class="btn ghost" style="flex:1" name="go" value="up">Crear cuenta</button></div>
<p class="mut small" style="margin:12px 0 0">Usa la misma cuenta en todos tus equipos.</p></form></div>
<div id="ov"><div id="md" role="dialog" aria-modal="true"></div></div>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore-compat.js"></script>
<script>
/* ====== PEGA AQUÍ TU CONFIGURACIÓN DE FIREBASE ====== */
const FB_CONFIG = {
  apiKey: "AIzaSyB0rFYn_MY_EHMrWT2q-_y_IWvBSqe7Szo",
  authDomain: "mi-agenda-39e68.firebaseapp.com",
  projectId: "mi-agenda-39e68",
  storageBucket: "mi-agenda-39e68.firebasestorage.app",
  messagingSenderId: "443609774800",
  appId: "1:443609774800:web:28ca52a64437995c7c7cd5"
};
/* ==================================================== */
{
const $=s=>document.querySelector(s);
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,'0');
const ymd=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const parse=s=>{const[a,b,c]=s.split('-').map(Number);return new Date(a,b-1,c)};
const MES=['enero','febrero','marzo','abril','mayo','junio','julio','agosto','septiembre','octubre','noviembre','diciembre'];
const DIA=['lunes','martes','miércoles','jueves','viernes','sábado','domingo'];
const dow=d=>(d.getDay()+6)%7;
const longDate=d=>DIA[dow(d)]+' '+d.getDate()+' de '+MES[d.getMonth()]+' de '+d.getFullYear();
const shortDate=s=>{const d=parse(s);return DIA[dow(d)].slice(0,3)+' '+d.getDate()+' '+MES[d.getMonth()].slice(0,3)};
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,7);
const today=()=>ymd(new Date());
const diff=(a,b)=>Math.round((parse(a)-parse(b))/864e5);

const HAB0=['Hacer mi cama','Lavarme los dientes','Lavarme la cara','Barrer mi pieza y pasillo','Leer 30 minutos','Bañarme','Ducharme','Desayuno','Almuerzo','Cena','Limpiar arena de los gatos','Estiramientos','Tiempo con Dios'].map((n,i)=>({id:'h'+(i+1),n}));
const FER={'2026-01-01':'Año Nuevo','2026-04-03':'Viernes Santo','2026-04-04':'Sábado Santo','2026-05-01':'Día del Trabajo','2026-05-21':'Glorias Navales','2026-06-21':'Día de los Pueblos Indígenas','2026-06-29':'San Pedro y San Pablo','2026-07-16':'Virgen del Carmen','2026-08-15':'Asunción de la Virgen','2026-09-18':'Independencia Nacional','2026-09-19':'Glorias del Ejército','2026-10-12':'Encuentro de Dos Mundos','2026-10-31':'Iglesias Evangélicas y Protestantes','2026-11-01':'Día de Todos los Santos','2026-12-08':'Inmaculada Concepción','2026-12-25':'Navidad','2027-01-01':'Año Nuevo','2027-03-26':'Viernes Santo','2027-03-27':'Sábado Santo','2027-05-01':'Día del Trabajo','2027-05-21':'Glorias Navales','2027-06-21':'Día de los Pueblos Indígenas','2027-06-28':'San Pedro y San Pablo','2027-07-16':'Virgen del Carmen','2027-08-15':'Asunción de la Virgen','2027-09-17':'Feriado de Fiestas Patrias','2027-09-18':'Independencia Nacional','2027-09-19':'Glorias del Ejército','2027-10-11':'Encuentro de Dos Mundos','2027-10-31':'Iglesias Evangélicas y Protestantes','2027-11-01':'Día de Todos los Santos','2027-12-08':'Inmaculada Concepción','2027-12-25':'Navidad'};
const TYPES={eval:{n:'Evaluación',c:'#d6405a'},imp:{n:'Fecha importante',c:'#7b4fd6'},cita:{n:'Cita',c:'#2f6fdb'},cumple:{n:'Cumpleaños',c:'#e38b00'},partido:{n:'Partido',c:'#139a68'}};
const CATS=['Personal','Estudio','Ideas','Pendientes'];

const UNI0=()=>({min:4,ramos:[],hor:{},metas:{w:'',g:{}}});
const S={habits:null,events:[],notes:[],logs:{},days:{},refl:{},uni:UNI0()};
const habits=()=>S.habits||HAB0;

/* ---------- guardado: nube (db) con respaldo local ---------- */
const LS='miagenda-v1';let col=null,mode='local';const dirty={},timers={},busy={};
const loadLocal=()=>{try{const j=JSON.parse(localStorage.getItem(LS)||'null');if(j)Object.assign(S,j)}catch(e){}S.uni=Object.assign(UNI0(),S.uni||{});S.days=S.days||{};S.refl=S.refl||{}};
const saveLocal=()=>{try{localStorage.setItem(LS,JSON.stringify(S))}catch(e){}};
const body=k=>k==='meta'?{habits:habits()}:k==='events'?{list:S.events}:k==='notes'?{list:S.notes}:k==='uni'?S.uni:k==='refl'?{m:S.refl}:k.startsWith('day-')?{days:S.days[k.slice(4)]||{}}:{days:S.logs[k.slice(4)]||{}};
function save(k){saveLocal();if(mode!=='db')return;dirty[k]=1;setSync('saving');clearTimeout(timers[k]);timers[k]=setTimeout(()=>flush(k),600)}
async function flush(k){
  if(busy[k]){busy[k]=2;return}
  busy[k]=1;let ok=true;
  try{await col.doc(k).set(JSON.parse(JSON.stringify(body(k))))}catch(e){ok=false;if(e&&e.code==='unavailable'){await new Promise(r=>setTimeout(r,800+Math.random()*800));try{await col.doc(k).set(JSON.parse(JSON.stringify(body(k))));ok=true}catch(e2){}}}
  const again=busy[k]===2;busy[k]=0;
  if(again){flush(k);return}
  if(ok){delete dirty[k];if(!Object.keys(dirty).length)setSync('ok')}else setSync('err');
}
function setSync(s){const el=$('#sync');el.className=s==='err'?'err':'';el.textContent={ok:'Sincronizado',saving:'Guardando…',load:'Cargando…',slow:'Sin conexión, reintentando',err:'No se pudo guardar',local:'Guardado en este equipo',offline:'Sin internet: se sincroniza al volver'}[s]||s}

/* ---------- navegación ---------- */
const VIEWS=['hoy','calendario','universidad','notas','resumen'];let view='hoy';
function route(){const h=location.hash.slice(1);view=VIEWS.includes(h)?h:'hoy';for(const v of VIEWS)$('#v-'+v).hidden=v!==view;document.querySelectorAll('nav a').forEach(a=>a.classList.toggle('on',a.dataset.v===view));render(true)}
let needR=false;
function render(force){
  const a=document.activeElement;
  if(!force&&a&&a.matches('#views input,#views textarea,#views select')){needR=true;return}
  $('#hoyTxt').textContent=longDate(new Date()).replace(/^./,c=>c.toUpperCase());
  ({hoy:rHoy,calendario:rCal,universidad:rUni,notas:rNotas,resumen:rRes})[view]();
}
document.addEventListener('focusout',()=>{if(needR){needR=false;setTimeout(()=>render(),0)}});

/* ---------- eventos del calendario ---------- */
function eventsOn(ds){return S.events.filter(e=>e.date===ds||(e.yearly&&e.date.slice(5)===ds.slice(5)&&ds>=e.date)).sort((a,b)=>(a.time||'99').localeCompare(b.time||'99'))}
function nextOcc(e,from){if(!e.yearly)return e.date>=from?e.date:null;let y=+from.slice(0,4);let d=y+e.date.slice(4);if(d<from)d=(y+1)+e.date.slice(4);return d<e.date?e.date:d}
function upcoming(n){const t=today(),list=[];
  for(const e of S.events){const d=nextOcc(e,t);if(d)list.push({d,t:evLabel(e),c:TYPES[e.type]?.c,ty:TYPES[e.type]?.n,id:e.id})}
  for(const d in FER)if(d>=t)list.push({d,t:FER[d],c:'#9aa8ac',ty:'Feriado'});
  return list.sort((a,b)=>a.d.localeCompare(b.d)).slice(0,n)}
const countdown=d=>{const k=diff(d,today());return k===0?'Hoy':k===1?'Mañana':'En '+k+' días'};

const semOf=ds=>+ds.slice(5,7)<=7?1:2;
const normG=v=>{v=String(v??'').trim();if(v==='')return'';let n=g1(v);if(n==null)return'';if(n>=10&&n<=70)n=n/10;return Math.min(7,Math.max(1,n)).toFixed(1)};
const evLabel=e=>e.title+(e.ramo?' · '+e.ramo:'');
const pruebas=()=>S.events.filter(e=>e.type==='eval').sort((a,b)=>a.date.localeCompare(b.date));
const DEFB=Array.from({length:8},(_,i)=>({id:'b'+(i+1),t:''}));
const hor=sm=>S.uni.hor[sm]||{b:[],c:{}};
const blocks=sm=>{const h=hor(sm);return h.b&&h.b.length?h.b:DEFB};
function setHor(sm,fn){const h=S.uni.hor[sm]||(S.uni.hor[sm]={b:[],c:{}});if(!h.b||!h.b.length)h.b=DEFB.map(x=>({...x}));if(!h.c)h.c={};fn(h);save('uni')}
function clasesOn(ds){const w=dow(parse(ds));if(w>5)return[];const sm=semOf(ds),h=hor(sm);return blocks(sm).map(b=>({t:b.t,x:(h.c||{})[b.id+':'+w]})).filter(c=>c.x&&c.x.trim())}

/* ---------- RUTINA ---------- */
let hd=today(),editH=false;
const mk=d=>d.slice(0,7);
const getMark=(d,h)=>S.logs[mk(d)]?.[d.slice(8)]?.[h];
const getDay=d=>S.days[mk(d)]?.[d.slice(8)]||{};
function setDay(d,f,v){const m=S.days[mk(d)]||(S.days[mk(d)]={}),k=d.slice(8),x=m[k]||(m[k]={});if(v===''||v==null||v===false||(Array.isArray(v)&&!v.length))delete x[f];else x[f]=v;if(!Object.keys(x).length)delete m[k];save('day-'+mk(d))}
const DROP='<svg width="24" height="30" viewBox="-12 -15 24 30" aria-hidden="true"><path d="M0 -13C4 -6 10 -1 10 5C10 10 5.5 13.5 0 13.5C-5.5 13.5 -10 10 -10 5C-10 -1 -4 -6 0 -13Z"/></svg>';
function miDia(){const D=getDay(hd),tk=D.t||[],ag=D.agua||0;
  return`<div class="card" style="margin-top:18px"><h3 style="font-size:20px">Mi día</h3>
  <div class="md">
    <div class="mdc"><span class="lab">Horas de estudio</span><div class="nr"><input class="num" data-dk="est" inputmode="decimal" value="${esc(D.est??'')}" placeholder="0" aria-label="Horas de estudio"><input data-dk="estq" value="${esc(D.estq||'')}" placeholder="¿Qué ramo o tema?" maxlength="80" aria-label="Qué estudié"></div></div>
    <div class="mdc"><span class="lab">Horas de sueño</span><div class="nr"><input class="num" data-dk="sue" inputmode="decimal" value="${esc(D.sue??'')}" placeholder="0" aria-label="Horas de sueño"><span class="mut small">horas dormidas</span></div></div>
    <div class="mdc"><span class="lab">Vasos de agua: ${ag} de 8</span><div class="drops">${[1,2,3,4,5,6,7,8].map(i=>`<button class="drop ${i<=ag?'on':''}" data-act="agua" data-v="${i}" aria-label="${i} vasos">${DROP}</button>`).join('')}</div></div>
    <div class="mdc"><span class="lab">Ejercicio</span><div class="nr"><button class="chkb ${D.ej?'on':''}" data-act="ej" aria-label="Hice ejercicio" aria-pressed="${D.ej?'true':'false'}">✓</button><input data-dk="ejq" value="${esc(D.ejq||'')}" placeholder="¿Qué hiciste y cuánto rato?" maxlength="80" aria-label="Qué ejercicio"></div></div>
  </div>
  <p class="sub">Prioridades del día</p>
  ${[1,2,3].map(i=>`<div class="pr"><span class="pn">${i}</span><input data-dk="p${i}" value="${esc(D['p'+i]||'')}" placeholder="Prioridad ${i}" maxlength="100" aria-label="Prioridad ${i}"></div>`).join('')}
  <p class="sub">Tareas</p>
  ${tk.map(t=>`<div class="tk ${t.c?'done':''}"><button class="chkb ${t.c?'on':''}" data-act="tk" data-id="${t.id}" aria-label="Tarea hecha">✓</button><input data-tk="${t.id}" value="${esc(t.x)}" aria-label="Tarea"><button class="ico" data-act="tkDel" data-id="${t.id}" aria-label="Eliminar tarea">×</button></div>`).join('')}
  <form id="addT" class="row" style="margin-top:8px"><input name="x" placeholder="Nueva tarea" maxlength="120" style="flex:1 1 200px"><button class="btn ghost">Agregar</button></form></div>`}
function setMark(d,h,v){const m=S.logs[mk(d)]||(S.logs[mk(d)]={});const day=m[d.slice(8)]||(m[d.slice(8)]={});if(day[h]===v)delete day[h];else day[h]=v;save('log-'+mk(d));render(true)}
function rHoy(){
  const hs=habits(),ok=hs.filter(h=>getMark(hd,h.id)===1).length,pct=hs.length?ok/hs.length:0,C=2*Math.PI*54;
  const isT=hd===today(),ev=eventsOn(hd),f=FER[hd];
  const evTxt=[f?'Feriado: '+f:'',...ev.map(e=>(TYPES[e.type]?.n||'')+': '+evLabel(e)+(e.time?' ('+e.time+')':''))].filter(Boolean);
  const cl=clasesOn(hd),np=pruebas().find(e=>e.date>=today()&&e.date!==hd);
  $('#v-hoy').innerHTML=`
  <div class="hoyHead">
    <div class="ring"><svg viewBox="0 0 120 120"><circle cx="60" cy="60" r="54" fill="none" stroke="var(--soft)" stroke-width="12"/><circle class="fg" cx="60" cy="60" r="54" fill="none" stroke="${pct===1?'var(--ok)':'var(--acc)'}" stroke-width="12" stroke-linecap="round" stroke-dasharray="${C}" stroke-dashoffset="${C*(1-pct)}"/></svg><b>${ok}/${hs.length}</b></div>
    <div><p class="mut small" style="margin:0 0 4px;font-weight:700">${isT?'Rutina de hoy':'Rutina del día'}</p><h2>${esc(longDate(parse(hd)).replace(/^./,c=>c.toUpperCase()))}</h2>
      <div class="row" style="margin-top:12px"><button class="ico" data-act="hd" data-n="-1" aria-label="Día anterior">‹</button><button class="ico" data-act="hd" data-n="1" aria-label="Día siguiente">›</button>${isT?'':'<button class="btn ghost" data-act="hd0">Volver a hoy</button>'}<input type="date" id="hdPick" value="${hd}" style="width:auto;flex:0 1 170px" aria-label="Elegir fecha"></div></div>
  </div>
  ${evTxt.length?`<p class="todayEv">En tu calendario: ${evTxt.map(esc).join(' · ')}</p>`:''}
  ${cl.length?`<p class="todayEv">Clases: ${cl.map(c=>esc((c.t?c.t+' ':'')+c.x.replace(/\n/g,' '))).join(' · ')}</p>`:''}
  ${isT&&np?`<p class="todayEv">Próxima prueba: <b>${esc(evLabel(np))}</b>, ${shortDate(np.date)} (${countdown(np.date).toLowerCase()})</p>`:''}
  ${editH?habEditor():`<div class="hl">${hs.map(h=>{const v=getMark(hd,h.id);return`<div class="hab ${v===1?'ok':v===0?'no':''}"><span>${esc(h.n)}</span><button class="mk y ${v===1?'on':''}" data-act="mark" data-h="${h.id}" data-v="1" aria-label="${esc(h.n)}: cumplido">✓</button><button class="mk n ${v===0?'on':''}" data-act="mark" data-h="${h.id}" data-v="0" aria-label="${esc(h.n)}: no cumplido">✗</button></div>`}).join('')||'<div class="empty-st">Aún no tienes hábitos. Toca «Editar hábitos» para agregar.</div>'}</div>`}
  <div class="row" style="margin-top:16px"><span class="mut small">Toca ✓ o ✗. Tocar de nuevo la misma marca la borra.</span><span class="sp"></span><button class="btn ${editH?'pri':'ghost'}" data-act="editH">${editH?'Listo':'Editar hábitos'}</button></div>
  ${miDia()}`;
}
function habEditor(){const hs=habits();return`<div class="card"><h3 style="font-size:20px;margin-bottom:10px">Mis hábitos</h3><div class="hl">${hs.map((h,i)=>`<div class="edit"><input value="${esc(h.n)}" data-ren="${h.id}" aria-label="Nombre del hábito"><button class="ico" data-act="mv" data-h="${h.id}" data-n="-1" ${i?'':'disabled'} aria-label="Subir">↑</button><button class="ico" data-act="mv" data-h="${h.id}" data-n="1" ${i<hs.length-1?'':'disabled'} aria-label="Bajar">↓</button><button class="ico" data-act="delH" data-h="${h.id}" aria-label="Eliminar" style="color:var(--no)">×</button></div>`).join('')}</div>
  <form id="addH" class="row" style="margin-top:14px"><input name="n" placeholder="Nuevo hábito, por ejemplo: Tomar 2 L de agua" style="flex:1 1 200px" maxlength="60"><button class="btn pri">Agregar</button></form>
  <p class="mut small" style="margin:10px 0 0">Si eliminas un hábito, deja de aparecer en la rutina y en el resumen.</p></div>`}
function setHabits(a){S.habits=a;save('meta')}

/* ---------- CALENDARIO ---------- */
const now=new Date();let cy=now.getFullYear()<2026?2026:now.getFullYear(),cm=now.getFullYear()<2026?0:now.getMonth(),sel=today()<'2026-01-01'?'2026-01-01':today();
function rCal(){
  const first=new Date(cy,cm,1),n=new Date(cy,cm+1,0).getDate(),off=dow(first),t=today();
  let cells='';for(let i=0;i<off;i++)cells+='<div class="cd empty"></div>';
  for(let d=1;d<=n;d++){const ds=cy+'-'+pad(cm+1)+'-'+pad(d),ev=eventsOn(ds);
    cells+=`<button class="cd${ds===t?' today':''}${ds===sel?' sel':''}${FER[ds]?' fer':''}${dow(new Date(cy,cm,d))>4?' we':''}" data-act="day" data-d="${ds}" aria-label="${d} de ${MES[cm]}${FER[ds]?', feriado':''}${ev.length?', '+ev.length+' evento(s)':''}"><span class="n">${d}</span><span class="dots">${ev.slice(0,4).map(e=>`<i style="background:${TYPES[e.type]?.c||'#888'}"></i>`).join('')}</span></button>`}
  const sev=eventsOn(sel),up=upcoming(6);let yo='';for(let y=2026;y<=2040;y++)yo+=`<option ${y===cy?'selected':''}>${y}</option>`;
  $('#v-calendario').innerHTML=`<div class="calWrap"><div>
  <div class="calHead"><button class="ico" data-act="cm" data-n="-1" ${cy===2026&&cm===0?'disabled':''} aria-label="Mes anterior">‹</button><h2>${MES[cm]}</h2><select id="cyPick" aria-label="Año">${yo}</select><button class="ico" data-act="cm" data-n="1" aria-label="Mes siguiente">›</button></div>
  <div class="grid">${['L','M','M','J','V','S','D'].map(w=>`<div class="wd">${w}</div>`).join('')}${cells}</div>
  <div class="legend">${Object.values(TYPES).map(x=>`<span><i style="background:${x.c}"></i>${x.n}</span>`).join('')}<span><i style="background:var(--no);border-radius:2px"></i>Número rojo: feriado</span></div>
  </div><div style="display:grid;gap:16px;align-content:start">
  <div class="card"><div class="row"><h3 style="font-size:20px">${esc(longDate(parse(sel)).replace(/^./,c=>c.toUpperCase()))}</h3></div>
    ${FER[sel]?`<p style="margin:8px 0 0;color:var(--no);font-weight:800">Feriado: ${esc(FER[sel])}</p>`:''}
    <div style="margin-top:6px">${sev.length?sev.map(evRow).join(''):`<p class="mut" style="margin:10px 0">Nada anotado este día.</p>`}</div>
    <button class="btn pri" data-act="newEv" style="margin-top:10px;width:100%">+ Agregar fecha</button></div>
  <div class="card"><h3 style="font-size:20px;margin-bottom:4px">Próximas fechas</h3>${up.length?up.map(u=>`<div class="ev"><span class="bar" style="background:${u.c}"></span><div><b>${esc(u.t)}</b><span class="mut small">${u.ty} · ${shortDate(u.d)}</span></div><span class="when">${countdown(u.d)}</span></div>`).join(''):'<p class="mut">Sin fechas próximas.</p>'}</div>
  </div></div>`;
}
function evRow(e){const x=TYPES[e.type]||{n:'',c:'#888'};return`<div class="ev"><span class="bar" style="background:${x.c}"></span><button class="lnk" data-act="editEv" data-id="${e.id}"><b>${esc(evLabel(e))}</b><span class="mut small">${x.n}${e.nota?' · nota '+esc(e.nota):''}${e.time?' · '+esc(e.time):''}${e.yearly?' · cada año':''}${e.note?' · '+esc(e.note):''}</span></button><span class="when">Editar</span></div>`}
function evForm(e){e=e||{date:sel,type:'imp'};
  openModal(`<h2>${e.id?'Editar fecha':'Nueva fecha'}</h2><form id="fEv" data-id="${e.id||''}">
  <label for="et">Título</label><input id="et" name="t" required maxlength="80" value="${esc(e.title)}" placeholder="Ej.: Certamen 1" list="tiposList"><datalist id="tiposList">${['Certamen','Control','Examen','Entrega','Laboratorio','Disertación','Práctico'].map(x=>`<option value="${x}">`).join('')}</datalist>
  <div class="row" style="align-items:flex-start"><div style="flex:1 1 160px"><label for="ed">Fecha</label><input id="ed" type="date" name="d" required value="${esc(e.date)}"></div><div style="flex:1 1 120px"><label for="eh">Hora (opcional)</label><input id="eh" type="time" name="h" value="${esc(e.time)}"></div></div>
  <label for="ety">Tipo</label><select id="ety" name="ty">${Object.entries(TYPES).map(([k,x])=>`<option value="${k}" ${k===e.type?'selected':''}>${x.n}</option>`).join('')}</select>
  <div id="evx" class="row" style="align-items:flex-start;${e.type==='eval'?'':'display:none'}"><div style="flex:1 1 180px"><label for="era">Ramo</label><input id="era" name="ra" maxlength="60" value="${esc(e.ramo)}" list="ramoList" placeholder="Ej.: Bioquímica"><datalist id="ramoList">${[...new Set(S.uni.ramos.map(x=>x.name).filter(Boolean))].map(x=>`<option value="${esc(x)}">`).join('')}</datalist></div><div style="flex:0 1 110px"><label for="eno">Nota</label><input id="eno" name="nt" inputmode="decimal" maxlength="4" value="${esc(e.nota)}" placeholder="—"></div></div>
  <label class="chk"><input type="checkbox" name="y" ${e.yearly||(!e.id&&e.type==='cumple')?'checked':''}> Se repite cada año</label>
  <label for="en">Nota (opcional)</label><input id="en" name="no" maxlength="140" value="${esc(e.note)}" placeholder="Lugar, materia, qué llevar…">
  <div class="mb">${e.id?'<button type="button" class="btn ghost" data-act="delEv" style="color:var(--no)">Eliminar</button>':''}<span class="sp"></span><button type="button" class="btn ghost" data-act="close">Cancelar</button><button class="btn pri">Guardar</button></div></form>`);
}

/* ---------- NOTAS ---------- */
let nq='',ncat='Todas';
function rNotas(){
  const cats=['Todas',...new Set([...CATS,...S.notes.map(n=>n.cat).filter(Boolean)])];
  if(!$('#nq'))$('#v-notas').innerHTML=`<div class="row"><h2 style="font-size:clamp(24px,5vw,34px);flex:1">Mis notas</h2><button class="btn pri" data-act="newNote">+ Nueva nota</button></div>
    <input id="nq" type="search" placeholder="Buscar en mis notas" style="margin-top:14px" aria-label="Buscar notas"><div class="chips" id="nchips"></div><div id="nlist"></div>`;
  $('#nchips').innerHTML=cats.map(c=>`<button class="chip ${c===ncat?'on':''}" data-act="ncat" data-c="${esc(c)}">${esc(c)}</button>`).join('');
  rNoteList();
}
function rNoteList(){const q=nq.toLowerCase();
  const list=S.notes.filter(n=>(ncat==='Todas'||n.cat===ncat)&&(!q||(n.title+' '+n.body).toLowerCase().includes(q))).sort((a,b)=>(b.upd||0)-(a.upd||0));
  $('#nlist').innerHTML=list.length?`<div class="notes">${list.map(n=>`<button class="note" data-act="editNote" data-id="${n.id}"><span class="tag">${esc(n.cat||'Personal')}</span><h3>${esc(n.title||'Sin título')}</h3><p>${esc(n.body)}</p><span class="mut small" style="margin-top:auto">${n.upd?shortDate(ymd(new Date(n.upd))):''}</span></button>`).join('')}</div>`
  :`<div class="empty-st">${S.notes.length?'Ninguna nota coincide con la búsqueda.':'Todavía no tienes notas. Toca «+ Nueva nota» para escribir la primera.'}</div>`}
function noteForm(n){n=n||{cat:ncat==='Todas'?'Personal':ncat};const cats=[...new Set([...CATS,...S.notes.map(x=>x.cat).filter(Boolean)])];
  openModal(`<h2>${n.id?'Editar nota':'Nueva nota'}</h2><form id="fNote" data-id="${n.id||''}">
  <label for="nt">Título</label><input id="nt" name="t" maxlength="80" value="${esc(n.title)}" placeholder="Título de la nota">
  <label for="nc">Categoría</label><input id="nc" name="c" list="catList" maxlength="30" value="${esc(n.cat)}"><datalist id="catList">${cats.map(c=>`<option value="${esc(c)}">`).join('')}</datalist>
  <label for="nb">Texto</label><textarea id="nb" name="b" placeholder="Escribe aquí…">${esc(n.body)}</textarea>
  <div class="mb">${n.id?'<button type="button" class="btn ghost" data-act="delNote" style="color:var(--no)">Eliminar</button>':''}<span class="sp"></span><button type="button" class="btn ghost" data-act="close">Cancelar</button><button class="btn pri">Guardar</button></div></form>`);
}

/* ---------- UNIVERSIDAD ---------- */
const g1=v=>{const n=parseFloat(String(v).replace(',','.'));return isNaN(n)?null:n};
function ramoCalc(r){let wp=0,ws=0,tot=0;for(const e of r.evals){const p=g1(e.pct)||0;tot+=p;const g=g1(e.grade);if(g!=null){wp+=p;ws+=g*p}}
  const min=S.uni.min||4,avg=wp?ws/wp:null,rem=Math.max(0,Math.min(100,tot)-wp),need=rem>0?(min*Math.min(100,tot)-ws)/rem:null;return{avg,wp,tot,need,rem,min}}
const f1=v=>v==null?'—':(Math.round(v*10)/10).toFixed(1);
function ramoSum(r){const c=ramoCalc(r);if(!r.evals.length)return'Agrega las evaluaciones del ramo con su porcentaje.';const out=[];
  if(Math.round(c.tot)!==100)out.push(`<span class="w">Las ponderaciones suman ${Math.round(c.tot)}% (deberían sumar 100%).</span>`);
  if(c.wp===0)out.push('Aún no tienes notas en este ramo.');
  else if(c.rem<=0)out.push(`Nota final: <b>${f1(c.avg)}</b> · ${c.avg>=c.min?'Aprobado':'Reprobado'}`);
  else{out.push(`Llevas evaluado el ${Math.round(c.wp)}% del ramo.`);
    out.push(c.need<=1?`Con lo que tienes ya apruebas con ${f1(c.min)}.`:c.need>7?`Necesitarías más de 7.0 en el ${Math.round(c.rem)}% que falta para llegar a ${f1(c.min)}.`:`Para aprobar con ${f1(c.min)} necesitas <b>${f1(Math.ceil(c.need*10)/10)}</b> de promedio en el ${Math.round(c.rem)}% que falta.`)}
  return out.join(' ')}
function avgCls(r){const c=ramoCalc(r);return c.avg==null?'':c.avg>=c.min?'ok':'bad'}
let uTab='notas',usem=semOf(today());
const UT=[['notas','Notas'],['horario','Horario'],['pruebas','Pruebas'],['metas','Metas']];
function rUni(){
  const semSeg=`<div class="seg" role="group" aria-label="Semestre"><button data-act="sem" data-s="1" class="${usem===1?'on':''}">1er semestre</button><button data-act="sem" data-s="2" class="${usem===2?'on':''}">2do semestre</button></div>`;
  const btn=uTab==='notas'?'<button class="btn pri" data-act="newRamo">+ Agregar ramo</button>':uTab==='pruebas'?'<button class="btn pri" data-act="newPrueba">+ Agregar prueba</button>':'';
  $('#v-universidad').innerHTML=`<div class="row"><h2 style="font-size:clamp(24px,5vw,34px);flex:1">Universidad</h2>${btn}</div>
  <div class="chips">${UT.map(([k,n])=>`<button class="chip ${k===uTab?'on':''}" data-act="uTab" data-t="${k}">${n}</button>`).join('')}</div>
  ${uTab==='notas'||uTab==='horario'?semSeg:''}
  <div id="uBody"></div>`;
  $('#uBody').innerHTML=uTab==='horario'?uHor():uTab==='pruebas'?uPru():uTab==='metas'?uMetas():uNotas();
}
function uHor(){const bl=blocks(usem),h=hor(usem),c=h.c||{},tw=usem===semOf(today())?dow(new Date()):-1;
  const D6=['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado'];
  return`<div class="scroll"><table class="hz"><thead><tr><th>Bloque</th>${D6.map((d,i)=>`<th class="${i===tw?'td':''}">${d}</th>`).join('')}</tr></thead><tbody>
  ${bl.map((b,bi)=>`<tr><th><div class="nr"><input data-hb="${b.id}" value="${esc(b.t)}" placeholder="08:30–10:00" aria-label="Horario del bloque ${bi+1}"><button class="ico" data-act="delB" data-b="${b.id}" aria-label="Eliminar bloque">×</button></div></th>${D6.map((d,i)=>`<td class="${i===tw?'td':''}"><textarea data-hc="${b.id}:${i}" placeholder="Ramo y sala" aria-label="${d} bloque ${bi+1}">${esc(c[b.id+':'+i]||'')}</textarea></td>`).join('')}</tr>`).join('')}
  </tbody></table></div>
  <div class="row" style="margin-top:10px"><button class="btn ghost" data-act="addB">+ Agregar bloque</button><span class="mut small">Desliza hacia el lado para ver todos los días. Tus clases aparecen en Rutina cada día.</span></div>`}
function pRow(e){const t=today(),past=e.date<t;return`<button class="prow" data-act="editEv" data-id="${e.id}"><span class="pdate">${parse(e.date).getDate()}<small>${MES[+e.date.slice(5,7)-1].slice(0,3)}</small></span><span><b>${esc(evLabel(e))}</b><br><span class="mut small">${shortDate(e.date)}${e.time?' · '+esc(e.time):''}${past?'':' · '+countdown(e.date)}</span></span><span class="pnota">${e.nota?esc(e.nota):past?'<span class="mut small">Anotar nota</span>':''}</span></button>`}
function uPru(){const P=pruebas(),t=today(),up=P.filter(e=>e.date>=t),pa=P.filter(e=>e.date<t).reverse();
  const ns=P.map(e=>g1(e.nota)).filter(v=>v!=null),avgP=ns.length?ns.reduce((a,b)=>a+b,0)/ns.length:null;
  if(!P.length)return'<div class="empty-st" style="margin-top:12px">Agrega tus pruebas con fecha, ramo y tipo. Aparecen solas en el calendario, en tu Rutina y aquí con la cuenta regresiva.</div>';
  return`<div class="kpis"><div class="kpi big"><div class="l">Próximas pruebas</div><div class="v">${up.length}</div><span class="small" style="opacity:.85">${up[0]?'la primera '+countdown(up[0].date).toLowerCase():'nada pendiente'}</span></div><div class="kpi"><div class="l">Promedio de tus pruebas</div><div class="v">${f1(avgP)}</div><span class="small mut">${ns.length} con nota</span></div></div>
  <div class="card"><h3 style="font-size:20px">Próximas</h3>${up.map(pRow).join('')||'<p class="mut">No tienes pruebas próximas.</p>'}</div>
  ${pa.length?`<div class="card" style="margin-top:16px"><h3 style="font-size:20px">Ya rendidas</h3>${pa.map(pRow).join('')}</div>`:''}`}
const MG=['Estudios','Salud y deporte','Personal','Para disfrutar','Cosas para hacer este año'];
function uMetas(){const M=S.uni.metas||{w:'',g:{}};
  return`<div class="card" style="margin-top:6px"><span class="lab">Mi palabra del año</span><input data-mw="1" value="${esc(M.w||'')}" placeholder="Ej.: Constancia" maxlength="40" style="font:700 22px Sora,Nunito,sans-serif" aria-label="Mi palabra del año"></div>
  <div class="mgrid">${MG.map(g=>{const L=(M.g||{})[g]||[],dn=L.filter(x=>x.c).length;return`<div class="card"><div class="row"><h3 style="font-size:19px;flex:1">${g}</h3><span class="mut small" style="font-weight:800">${dn} de ${L.length}</span></div>
    ${L.map(x=>`<div class="tk ${x.c?'done':''}"><button class="chkb ${x.c?'on':''}" data-act="mt" data-g="${g}" data-id="${x.id}" aria-label="Meta cumplida">✓</button><input data-mx="${g}|${x.id}" value="${esc(x.x)}" aria-label="Meta"><button class="ico" data-act="mtDel" data-g="${g}" data-id="${x.id}" aria-label="Eliminar meta">×</button></div>`).join('')}
    <form class="addM row" data-g="${g}" style="margin-top:8px"><input name="x" placeholder="Nueva meta" maxlength="120" style="flex:1 1 160px"><button class="btn ghost">Agregar</button></form></div>`}).join('')}</div>`}
const metaList=g=>{const M=S.uni.metas||(S.uni.metas={w:'',g:{}});M.g=M.g||{};return M.g[g]||(M.g[g]=[])};
function uNotas(){const R=S.uni.ramos.filter(r=>(r.sem||1)===usem),cs=R.map(ramoCalc).filter(c=>c.avg!=null);
  const gen=cs.length?cs.reduce((a,c)=>a+c.avg,0)/cs.length:null,okN=cs.filter(c=>c.avg>=c.min).length;
  return`<div class="row small mut" style="margin-top:4px"><span>Escala de 1.0 a 7.0. Nota para aprobar:</span><input id="uMin" inputmode="decimal" value="${f1(S.uni.min||4)}" style="width:80px;text-align:center" aria-label="Nota para aprobar"></div>
  ${R.length?`<div class="kpis"><div class="kpi big"><div class="l">Promedio general</div><div class="v">${f1(gen)}</div><span class="small" style="opacity:.85">promedio de tus ramos con notas</span></div>
    <div class="kpi"><div class="l">Ramos aprobando</div><div class="v">${okN}<span style="font-size:22px"> de ${cs.length}</span></div><span class="small mut">con las notas que llevas</span></div></div>`:''}
  ${R.map(r=>`<div class="card ramo" id="r-${r.id}"><div class="rh"><input value="${esc(r.name)}" data-rn="${r.id}" aria-label="Nombre del ramo" placeholder="Nombre del ramo"><span class="avg ${avgCls(r)}" id="ra-${r.id}">${f1(ramoCalc(r).avg)}</span><button class="ico" data-act="delRamo" data-r="${r.id}" aria-label="Eliminar ramo" style="color:var(--no)">×</button></div>
    ${r.evals.length?`<div class="er hd"><span>Evaluación</span><span>%</span><span>Nota</span><span></span></div>`:''}
    ${r.evals.map(e=>`<div class="er"><input value="${esc(e.name)}" data-ef="${r.id}|${e.id}|name" placeholder="Ej.: Prueba 1" aria-label="Evaluación"><input value="${esc(e.pct)}" inputmode="decimal" data-ef="${r.id}|${e.id}|pct" placeholder="%" aria-label="Porcentaje"><input class="g" value="${esc(e.grade)}" inputmode="decimal" data-ef="${r.id}|${e.id}|grade" placeholder="—" aria-label="Nota"><button class="ico" data-act="delEval" data-r="${r.id}" data-e="${e.id}" aria-label="Eliminar evaluación">×</button></div>`).join('')}
    <button class="btn ghost" data-act="newEval" data-r="${r.id}" style="margin-top:10px">+ Agregar evaluación</button>
    <div class="rsum" id="rs-${r.id}">${ramoSum(r)}</div></div>`).join('')||'<div class="empty-st" style="margin-top:16px">Agrega tus ramos y, dentro de cada uno, sus evaluaciones con el porcentaje y la nota. La app calcula tu promedio y cuánto necesitas para aprobar.</div>'}`;
}
function updRamo(r){const a=$('#ra-'+r.id),s2=$('#rs-'+r.id);if(a){a.textContent=f1(ramoCalc(r).avg);a.className='avg '+avgCls(r)}if(s2)s2.innerHTML=ramoSum(r)}

/* ---------- RESUMEN ---------- */
let ry=now.getFullYear(),rm=now.getMonth();
function stats(y,m){
  const log=S.logs[y+'-'+pad(m+1)]||{},n=new Date(y,m+1,0).getDate(),t=new Date();let upto=n;
  if(y>t.getFullYear()||(y===t.getFullYear()&&m>t.getMonth()))upto=0;else if(y===t.getFullYear()&&m===t.getMonth())upto=t.getDate();
  const hs=habits();
  const per=hs.map(h=>{let ok=0,no=0;for(let d=1;d<=upto;d++){const v=log[pad(d)]?.[h.id];if(v===1)ok++;else if(v===0)no++}return{h,ok,no,pct:upto?ok/upto:null}});
  const daily=[];for(let d=1;d<=n;d++){if(d>upto){daily.push(null);continue}let ok=0;for(const h of hs)if(log[pad(d)]?.[h.id]===1)ok++;daily.push(hs.length?ok/hs.length:0)}
  const tot=upto&&hs.length?per.reduce((a,p)=>a+p.ok,0)/(upto*hs.length):null;
  let perfect=0;daily.forEach(v=>{if(v===1)perfect++});
  const marks=per.reduce((a,p)=>a+p.ok+p.no,0);
  if(!marks){per.forEach(p=>p.pct=null);return{per,daily:daily.map(v=>v==null?null:0),tot:null,upto,n,perfect:0,marks}}
  return{per,daily,tot,upto,n,perfect,marks};
}
const P=v=>v==null?'—':Math.round(v*100)+'%';
const fh=v=>v==null?'—':String(Math.round(v*10)/10).replace('.',',');
function dstats(y,m){const D=S.days[y+'-'+pad(m+1)]||{},n=new Date(y,m+1,0).getDate();let est=0,sue=0,ns=0,ej=0,ag=0,na=0,any=false;const hrs=[];
  for(let d=1;d<=n;d++){const x=D[pad(d)]||{};if(Object.keys(x).length)any=true;const e=g1(x.est)||0;hrs.push(e);est+=e;const s2=g1(x.sue);if(s2){sue+=s2;ns++}if(x.ej)ej++;if(x.agua){ag+=x.agua;na++}}
  return{any,est,hrs,sue:ns?sue/ns:null,ej,agua:na?ag/na:null,n}}
const RF=[['mejor','Lo mejor del mes'],['aprendi','Lo que aprendí'],['mejorar','Lo que quiero mejorar'],['agradezco','Estoy agradecida por'],['prox','Mi objetivo para el próximo mes']];
function dChip(a,b){if(a==null||b==null)return'<span class="delta eq">sin datos</span>';const d=Math.round((a-b)*100);return`<span class="delta ${d>0?'up':d<0?'dn':'eq'}">${d>0?'▲ +':d<0?'▼ ':''}${d} pts</span>`}
function rRes(){
  const cur=stats(ry,rm),py=rm?ry:ry-1,pm=rm?rm-1:11,prev=stats(py,pm);
  const isCur=ry===now.getFullYear()&&rm===now.getMonth();
  const ranked=cur.per.filter(p=>p.pct!=null).sort((a,b)=>b.pct-a.pct);
  const best=ranked[0],worst=ranked[ranked.length-1];
  $('#v-resumen').innerHTML=`
  <div class="calHead"><button class="ico" data-act="rm" data-n="-1" aria-label="Mes anterior">‹</button><h2>${MES[rm]} ${ry}</h2><button class="ico" data-act="rm" data-n="1" aria-label="Mes siguiente">›</button></div>
  <p class="mut small" style="margin:0">${cur.upto?(isCur?`Mes en curso: cuenta del 1 al ${cur.upto} de ${MES[rm]}. Los días sin marcar cuentan como no cumplidos.`:`Mes completo: ${cur.n} días. Los días sin marcar cuentan como no cumplidos.`):'Este mes aún no comienza.'}</p>
  <div class="kpis">
    <div class="kpi big"><div class="l">Cumplimiento del mes</div><div class="v">${P(cur.tot)}</div>${dChip(cur.tot,prev.tot)} <span class="small" style="opacity:.85">vs ${MES[pm]}</span></div>
    <div class="kpi"><div class="l">Mes anterior (${MES[pm]})</div><div class="v">${P(prev.tot)}</div></div>
    <div class="kpi"><div class="l">Días perfectos (todo ✓)</div><div class="v">${cur.perfect}</div><span class="small mut">de ${cur.upto} días</span></div>
  </div>
  <div class="card"><h3 style="font-size:20px">Cumplimiento por hábito</h3>
  <div class="keyl"><span><i style="background:var(--band)"></i>${MES[rm]}</span><span><i style="background:var(--acc);width:4px"></i>${MES[pm]}</span></div>
  <div class="bars">${cur.per.map((p,i)=>{const q=prev.per[i];return`<div class="br"><span class="nm">${esc(p.h.n)}</span><div class="trk"><div class="f" style="width:${(p.pct||0)*100}%"></div>${q.pct!=null?`<div class="p" style="left:calc(${q.pct*100}% - 1.5px)"></div>`:''}</div><span class="pc">${P(p.pct)}</span>${dChip(p.pct,q.pct)}</div>`}).join('')||'<p class="mut">Sin hábitos.</p>'}</div></div>
  <div class="card" style="margin-top:16px"><h3 style="font-size:20px">Cumplimiento día a día</h3><p class="mut small" style="margin:4px 0 0">Altura de la barra: porcentaje de hábitos marcados con ✓ ese día.</p>
  <div class="days">${cur.daily.map((v,i)=>`<div class="${v==null?'fut':''}" style="height:${v==null?4:Math.max(v*100,1.5)}%" title="${i+1} de ${MES[rm]}: ${P(v)}"></div>`).join('')}</div>
  <div class="daysL">${cur.daily.map((v,i)=>`<span>${(i+1)%5===0||i===0?i+1:''}</span>`).join('')}</div></div>
  ${best?`<div class="call"><div class="kpi"><div class="l">Tu hábito más firme</div><div style="font:700 22px Sora,sans-serif;margin:6px 0">${esc(best.h.n)}</div><span class="mut">${P(best.pct)} de los días</span></div>
  <div class="kpi"><div class="l">Para reforzar</div><div style="font:700 22px Sora,sans-serif;margin:6px 0">${esc(worst.h.n)}</div><span class="mut">${P(worst.pct)} de los días</span></div></div>`:''}
  ${(()=>{const a=dstats(ry,rm),b=dstats(py,pm),mx=Math.max(4,...a.hrs),dh=a.est-b.est;
   return`<div class="card" style="margin-top:16px"><h3 style="font-size:20px">Estudio y bienestar</h3><p class="mut small" style="margin:4px 0 0">Sale de lo que anotas en «Mi día», en la pestaña Rutina.</p>
   <div class="kpis" style="margin-bottom:8px"><div class="kpi"><div class="l">Horas de estudio</div><div class="v">${fh(a.est)} h</div>${b.any?`<span class="delta ${dh>0?'up':dh<0?'dn':'eq'}">${dh>0?'▲ +':dh<0?'▼ ':''}${fh(dh)} h vs ${MES[pm]}</span>`:''}</div>
   <div class="kpi"><div class="l">Sueño promedio</div><div class="v">${a.sue==null?'—':fh(a.sue)+' h'}</div></div>
   <div class="kpi"><div class="l">Días con ejercicio</div><div class="v">${a.ej}</div></div>
   <div class="kpi"><div class="l">Vasos de agua al día</div><div class="v">${fh(a.agua)}</div><span class="small mut">promedio de los días anotados</span></div></div>
   <p class="mut small" style="margin:0">Horas de estudio por día</p>
   <div class="days est">${a.hrs.map((v,i)=>`<div class="${v?'':'fut'}" style="height:${v?Math.max(v/mx*100,3):3}%" title="${i+1} de ${MES[rm]}: ${fh(v)} h"></div>`).join('')}</div>
   <div class="daysL">${a.hrs.map((v,i)=>`<span>${(i+1)%5===0||i===0?i+1:''}</span>`).join('')}</div></div>`})()}
  <div class="card" style="margin-top:16px"><h3 style="font-size:20px">Reflexión de ${MES[rm]}</h3>
   <div class="refl">${RF.map(([k,n])=>`<div><label for="rf-${k}">${n}</label><textarea id="rf-${k}" data-rf="${k}" placeholder="Escribe aquí…">${esc((S.refl[ry+'-'+pad(rm+1)]||{})[k]||'')}</textarea></div>`).join('')}</div></div>`;
}

/* ---------- modal ---------- */
function openModal(h){$('#md').innerHTML=h;$('#ov').classList.add('show');setTimeout(()=>{const i=$('#md input');if(i&&!i.value)i.focus()},50)}
function closeModal(){$('#ov').classList.remove('show');$('#md').innerHTML='';if(needR){needR=false;render()}}
$('#ov').addEventListener('click',e=>{if(e.target.id==='ov')closeModal()});
document.addEventListener('keydown',e=>{if(e.key==='Escape'&&$('#ov').classList.contains('show'))closeModal()});

/* ---------- acciones ---------- */
let armed=null;
function arm(btn,key,fn){if(armed===key){armed=null;fn()}else{armed=key;btn.textContent='¿Seguro? Toca otra vez';setTimeout(()=>{if(armed===key)armed=null},4000)}}
document.addEventListener('click',e=>{
  const b=e.target.closest('[data-act]');if(!b)return;const a=b.dataset.act;
  if(a==='mark')setMark(hd,b.dataset.h,+b.dataset.v);
  else if(a==='hd'){const d=parse(hd);d.setDate(d.getDate()+ +b.dataset.n);hd=ymd(d);render(true)}
  else if(a==='hd0'){hd=today();render(true)}
  else if(a==='editH'){editH=!editH;render(true)}
  else if(a==='mv'){const hs=[...habits()],i=hs.findIndex(h=>h.id===b.dataset.h),j=i+ +b.dataset.n;if(j<0||j>=hs.length)return;[hs[i],hs[j]]=[hs[j],hs[i]];setHabits(hs);render(true)}
  else if(a==='delH')arm(b,'h'+b.dataset.h,()=>{setHabits(habits().filter(h=>h.id!==b.dataset.h));render(true)});
  else if(a==='cm'){cm+= +b.dataset.n;if(cm<0){cm=11;cy--}if(cm>11){cm=0;cy++}if(cy<2026){cy=2026;cm=0}const t=today();sel=mk(t)===cy+'-'+pad(cm+1)?t:cy+'-'+pad(cm+1)+'-01';render(true)}
  else if(a==='day'){sel=b.dataset.d;render(true)}
  else if(a==='newEv')evForm();
  else if(a==='editEv')evForm(S.events.find(x=>x.id===b.dataset.id));
  else if(a==='delEv'){const id=$('#fEv').dataset.id;arm(b,'e'+id,()=>{S.events=S.events.filter(x=>x.id!==id);save('events');closeModal();render(true)})}
  else if(a==='newNote')noteForm();
  else if(a==='editNote')noteForm(S.notes.find(x=>x.id===b.dataset.id));
  else if(a==='delNote'){const id=$('#fNote').dataset.id;arm(b,'n'+id,()=>{S.notes=S.notes.filter(x=>x.id!==id);save('notes');closeModal();render(true)})}
  else if(a==='ncat'){ncat=b.dataset.c;rNotas()}
  else if(a==='rm'){rm+= +b.dataset.n;if(rm<0){rm=11;ry--}if(rm>11){rm=0;ry++}render(true)}
  else if(a==='close')closeModal();
  else if(a==='agua'){const v=+b.dataset.v,c=getDay(hd).agua||0;setDay(hd,'agua',c===v?v-1:v);render(true)}
  else if(a==='ej'){setDay(hd,'ej',getDay(hd).ej?0:1);render(true)}
  else if(a==='tk'){const L=(getDay(hd).t||[]).map(t=>t.id===b.dataset.id?{...t,c:t.c?0:1}:t);setDay(hd,'t',L);render(true)}
  else if(a==='tkDel'){setDay(hd,'t',(getDay(hd).t||[]).filter(t=>t.id!==b.dataset.id));render(true)}
  else if(a==='uTab'){uTab=b.dataset.t;render(true)}
  else if(a==='sem'){usem=+b.dataset.s;render(true)}
  else if(a==='addB'){setHor(usem,h=>h.b.push({id:'b'+uid(),t:''}));render(true)}
  else if(a==='delB')arm(b,'b'+b.dataset.b,()=>{setHor(usem,h=>{h.b=h.b.filter(x=>x.id!==b.dataset.b);for(const k in h.c)if(k.startsWith(b.dataset.b+':'))delete h.c[k]});render(true)});
  else if(a==='newPrueba')evForm({date:today(),type:'eval'});
  else if(a==='mt'){const L=metaList(b.dataset.g),x=L.find(i=>i.id===b.dataset.id);if(x){x.c=x.c?0:1;save('uni');render(true)}}
  else if(a==='mtDel'){const M=S.uni.metas;M.g[b.dataset.g]=metaList(b.dataset.g).filter(i=>i.id!==b.dataset.id);save('uni');render(true)}
  else if(a==='newRamo'){const id=uid();S.uni.ramos.push({id,name:'',evals:[],sem:usem});save('uni');render(true);setTimeout(()=>{const i=document.querySelector(`[data-rn="${id}"]`);if(i){i.focus();i.scrollIntoView({block:'center'})}},0)}
  else if(a==='delRamo')arm(b,'r'+b.dataset.r,()=>{S.uni.ramos=S.uni.ramos.filter(x=>x.id!==b.dataset.r);save('uni');render(true)});
  else if(a==='newEval'){const r2=S.uni.ramos.find(x=>x.id===b.dataset.r);if(!r2)return;const id=uid();r2.evals.push({id,name:'',pct:'',grade:''});save('uni');render(true);setTimeout(()=>{const i=document.querySelector(`[data-ef="${r2.id}|${id}|name"]`);if(i)i.focus()},0)}
  else if(a==='delEval')arm(b,'v'+b.dataset.e,()=>{const r2=S.uni.ramos.find(x=>x.id===b.dataset.r);if(!r2)return;r2.evals=r2.evals.filter(x=>x.id!==b.dataset.e);save('uni');render(true)});
  else if(a==='acct'){const u=window.firebase&&firebase.apps.length?firebase.auth().currentUser:null;openModal(u?`<h2>Tu cuenta</h2><p>${esc(u.email)}</p><p class="mut small">Tus datos se guardan en esta cuenta y se sincronizan entre tus equipos.</p><div class="mb"><span class="sp"></span><button type="button" class="btn ghost" data-act="close">Cerrar</button><button type="button" class="btn danger" data-act="logout">Cerrar sesión</button></div>`:`<h2>Guardado en este equipo</h2><p class="mut">La sincronización todavía no está configurada.</p><div class="mb"><span class="sp"></span><button type="button" class="btn pri" data-act="close">Entendido</button></div>`)}
  else if(a==='logout'){firebase.auth().signOut().then(()=>{try{localStorage.removeItem(LS)}catch(e){}location.reload()})}
});
document.addEventListener('submit',e=>{e.preventDefault();const f=e.target;
  if(f.id==='fLogin'){const up=(e.submitter&&e.submitter.value)==='up',au=firebase.auth();$('#lerr').textContent='';
    (up?au.createUserWithEmailAndPassword(f.e.value.trim(),f.p.value):au.signInWithEmailAndPassword(f.e.value.trim(),f.p.value)).catch(err=>{const c=err.code||'';
      $('#lerr').textContent=c.includes('email-already')?'Ese correo ya tiene cuenta: toca «Entrar».':c.includes('weak-password')?'La contraseña debe tener al menos 6 caracteres.':c.includes('invalid-email')?'Revisa el correo.':c.includes('network')?'Sin conexión a internet.':'Correo o contraseña incorrectos.'});return}
  if(f.id==='addT'){const x=f.x.value.trim();if(!x)return;setDay(hd,'t',[...(getDay(hd).t||[]),{id:uid(),x,c:0}]);render(true);setTimeout(()=>{const i=$('#addT input');if(i)i.focus()},0);return}
  if(f.classList.contains('addM')){const x=f.x.value.trim(),g=f.dataset.g;if(!x)return;metaList(g).push({id:uid(),x,c:0});save('uni');render(true);setTimeout(()=>{const i=document.querySelector(`.addM[data-g="${g}"] input`);if(i)i.focus()},0);return}
  if(f.id==='addH'){const n=f.n.value.trim();if(!n)return;setHabits([...habits(),{id:'h'+uid(),n}]);render(true);setTimeout(()=>{const i=$('#addH input');if(i)i.focus()},0)}
  else if(f.id==='fEv'){const id=f.dataset.id,e2={id:id||uid(),title:f.t.value.trim(),date:f.d.value,time:f.h.value,type:f.ty.value,yearly:f.y.checked,note:f.no.value.trim()};if(e2.type==='eval'){e2.ramo=f.ra.value.trim();e2.nota=normG(f.nt.value)}if(!e2.title||!e2.date)return;
    S.events=id?S.events.map(x=>x.id===id?e2:x):[...S.events,e2];save('events');sel=e2.date;cy=+e2.date.slice(0,4);cm=+e2.date.slice(5,7)-1;if(cy<2026){cy=2026;cm=0}closeModal();render(true)}
  else if(f.id==='fNote'){const id=f.dataset.id,n={id:id||uid(),title:f.t.value.trim(),cat:f.c.value.trim()||'Personal',body:f.b.value,upd:Date.now()};if(!n.title&&!n.body.trim())return;
    S.notes=id?S.notes.map(x=>x.id===id?n:x):[n,...S.notes];save('notes');closeModal();render(true)}
});
document.addEventListener('change',e=>{const t=e.target;
  if(t.dataset.dk){const f=t.dataset.dk;let v=t.value.trim();if(f==='est'||f==='sue'){const n=g1(v);v=n==null?'':Math.max(0,Math.min(24,Math.round(n*10)/10));t.value=v===''?'':String(v)}setDay(hd,f,v);return}
  if(t.dataset.tk){setDay(hd,'t',(getDay(hd).t||[]).map(x=>x.id===t.dataset.tk?{...x,x:t.value.trim()}:x));return}
  if(t.dataset.hb){setHor(usem,h=>{const x=h.b.find(i=>i.id===t.dataset.hb);if(x)x.t=t.value.trim()});return}
  if(t.dataset.hc){setHor(usem,h=>{const v=t.value.trim();if(v)h.c[t.dataset.hc]=v;else delete h.c[t.dataset.hc]});return}
  if(t.dataset.mw){S.uni.metas=S.uni.metas||{w:'',g:{}};S.uni.metas.w=t.value.trim();save('uni');return}
  if(t.dataset.mx){const[g,id]=t.dataset.mx.split('|'),x=metaList(g).find(i=>i.id===id);if(x){x.x=t.value.trim();save('uni')}return}
  if(t.dataset.rf){const k=ry+'-'+pad(rm+1),o=S.refl[k]||(S.refl[k]={}),v=t.value.trim();if(v)o[t.dataset.rf]=v;else delete o[t.dataset.rf];if(!Object.keys(o).length)delete S.refl[k];save('refl');return}
  if(t.id==='ety'){const x=$('#evx');if(x)x.style.display=t.value==='eval'?'':'none';return}
  if(t.id==='eno'){t.value=normG(t.value);return}
  if(t.dataset.rn){const r2=S.uni.ramos.find(x=>x.id===t.dataset.rn);if(r2){r2.name=t.value.trim();save('uni')}return}
  if(t.dataset.ef){const[rid,eid,fl]=t.dataset.ef.split('|'),r2=S.uni.ramos.find(x=>x.id===rid),ev=r2&&r2.evals.find(x=>x.id===eid);if(!ev)return;
    let v=t.value.trim();if(fl==='grade'&&v!==''){let n=g1(v);if(n==null){v=''}else{if(n>=10&&n<=70)n=n/10;n=Math.min(7,Math.max(1,n));v=n.toFixed(1)}t.value=v}
    if(fl==='pct'&&v!==''){const n=g1(v);v=n==null?'':String(Math.max(0,Math.min(100,n)));t.value=v}
    ev[fl]=v;save('uni');updRamo(r2);return}
  if(t.id==='uMin'){const n=g1(t.value);if(n!=null&&n>=1&&n<=7){S.uni.min=n;save('uni');S.uni.ramos.forEach(updRamo)}t.value=f1(S.uni.min);return}
  if(t.dataset.ren){const v=t.value.trim();if(!v)return;setHabits(habits().map(h=>h.id===t.dataset.ren?{...h,n:v}:h))}
  else if(t.id==='hdPick'&&t.value){hd=t.value;render(true)}
  else if(t.id==='cyPick'){cy=+t.value;sel=cy+'-'+pad(cm+1)+'-01';render(true)}
});
document.addEventListener('input',e=>{if(e.target.id==='nq'){nq=e.target.value;rNoteList()}});
window.addEventListener('hashchange',route);

/* ---------- arranque ---------- */
loadLocal();route();setSync('local');
if('serviceWorker' in navigator)navigator.serviceWorker.register('sw.js').catch(()=>{});
if(FB_CONFIG&&window.firebase){
  firebase.initializeApp(FB_CONFIG);
  const fs=firebase.firestore();
  try{fs.enablePersistence({synchronizeTabs:true}).catch(()=>{})}catch(e){}
  let unsub=null;
  firebase.auth().onAuthStateChanged(u=>{
    if(unsub){unsub();unsub=null}
    if(!u){mode='local';col=null;$('#login').classList.add('show');return}
    $('#login').classList.remove('show');
    col=fs.collection('users').doc(u.uid).collection('agenda');mode='db';setSync('load');
    let first=true;const tm=setTimeout(()=>{if(first)setSync('slow')},10000);
    unsub=col.onSnapshot({includeMetadataChanges:true},snap=>{
      for(const doc of snap.docs){const k=doc.id;if(dirty[k]||busy[k])continue;const b=JSON.parse(JSON.stringify(doc.data()||{}));
        if(k==='meta')S.habits=Array.isArray(b.habits)?b.habits:null;
        else if(k==='events')S.events=Array.isArray(b.list)?b.list:[];
        else if(k==='notes')S.notes=Array.isArray(b.list)?b.list:[];
        else if(k==='uni'){S.uni=Object.assign(UNI0(),b);S.uni.min=+S.uni.min||4;if(!Array.isArray(S.uni.ramos))S.uni.ramos=[]}
        else if(k==='refl')S.refl=b.m||{};
        else if(k.startsWith('day-'))S.days[k.slice(4)]=b.days||{};
        else if(k.startsWith('log-'))S.logs[k.slice(4)]=b.days||{};}
      if(!snap.metadata.fromCache){clearTimeout(tm);
        if(first){first=false;const have=new Set(snap.docs.map(x=>x.id));
          if(S.habits&&!have.has('meta'))save('meta');
          if(S.events.length&&!have.has('events'))save('events');
          if(S.notes.length&&!have.has('notes'))save('notes');
          if(!have.has('uni')&&JSON.stringify(S.uni)!==JSON.stringify(UNI0()))save('uni');
          if(Object.keys(S.refl).length&&!have.has('refl'))save('refl');
          for(const k in S.days)if(!have.has('day-'+k)&&Object.keys(S.days[k]).length)save('day-'+k);
          for(const k in S.logs)if(!have.has('log-'+k)&&Object.keys(S.logs[k]).length)save('log-'+k);}
        if(!Object.keys(dirty).length)setSync('ok');}
      else if(!navigator.onLine)setSync('offline');
      saveLocal();
      if(!$('#ov').classList.contains('show'))render();else needR=true;
    },()=>{clearTimeout(tm);setSync('err')});
  });
}
}
</script>
</body>
</html>
