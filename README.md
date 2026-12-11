[index.html](https://github.com/user-attachments/files/36217618/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>Дневник тренировок</title>
<meta name="theme-color" content="#d9f5b0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Дневник">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icon-192.png">
<link rel="apple-touch-icon" href="icon-180.png">
<style>
:root{color-scheme:light;--bg:light-dark(#d9f5b0,#1a2b12);--card:light-dark(#f3fde6,#243a19);--pill:light-dark(#c9ec96,#2e4a20);--line:light-dark(#a5d46e,#3c5a2a);--ink:light-dark(#111111,#f1fbe6);--mut:light-dark(#3a3a3a,#b5cba6);--acc:light-dark(#4caf1a,#a6f04a);--acc2:light-dark(#161616,#b8f56a);--ok:light-dark(#1f8a4c,#5fd38f);--okbg:light-dark(#e3f4e9,#1b3326);--bad:light-dark(#c0392b,#ff7b6b)}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 -apple-system,system-ui,"Segoe UI",Roboto,sans-serif;overflow-x:clip;padding-bottom:150px}
button,input,select,textarea{font:inherit;color:inherit}
button{cursor:pointer;border-radius:12px;min-height:44px;padding:0 16px;background:var(--card);border:1px solid var(--line)}
button.pri{background:var(--acc);border-color:var(--acc);color:#1a1205;font-weight:700}
button.ghost{background:none;border-color:transparent;color:var(--mut)}
button.wide{width:100%}
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px solid var(--acc);outline-offset:1px}
input,select,textarea{min-height:44px;border-radius:12px;border:1px solid var(--line);background:var(--card);padding:8px 12px;font-size:16px;width:100%}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
header{position:sticky;top:0;z-index:5;background:var(--bg);border-bottom:1px solid var(--line);padding:calc(8px + env(safe-area-inset-top)) max(4vw,12px) 8px;display:flex;align-items:center;gap:8px;min-height:58px}
header h1{font-size:20px;line-height:1.15;margin:0;font-weight:800;flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
#back{width:44px;padding:0;font-size:24px}
main{max-width:640px;margin:0 auto;padding:14px max(4vw,12px)}
#note{font-size:13px;color:var(--mut);margin:0 0 10px}
#note.warn{color:var(--bad)}
nav{position:fixed;bottom:0;left:0;right:0;z-index:6;background:var(--card);border-top:1px solid var(--line);display:grid;grid-template-columns:repeat(5,minmax(0,1fr));padding-bottom:env(safe-area-inset-bottom)}
nav button{border:0;border-radius:0;background:none;font-size:12px;color:var(--mut);display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;min-height:60px;padding:4px}
nav button b{font-size:20px;line-height:1}
nav button.on{color:var(--acc2);font-weight:700}
.list{background:var(--card);border:1px solid var(--line);border-radius:16px;overflow:hidden;margin:0 0 14px}
.row{display:flex;align-items:center;gap:10px;padding:12px 14px;border-bottom:1px solid var(--line);min-height:56px}
.row:last-child{border-bottom:0}
.row.tap{cursor:pointer}.row.tap:hover{background:color-mix(in srgb,var(--acc) 7%,transparent)}
.row .grow{flex:1}.row small{display:block;color:var(--mut);font-size:13px}
.row button{min-height:40px;padding:0 12px}
.chev{color:var(--mut);font-size:20px}
h2{font-size:13px;color:var(--mut);font-weight:500;margin:18px 4px 8px}
.btns{display:flex;gap:8px;flex-wrap:wrap;margin:0 0 14px}.btns>*{flex:1 1 auto}
.chips{display:flex;gap:6px;overflow-x:auto;padding:2px 0 10px}
.chips button{flex:none;min-height:36px;border-radius:99px;font-size:14px}
.chips button.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}
.empty{text-align:center;color:var(--mut);padding:24px 16px}
.hero{background:#13210c;color:#f2efe8;border-radius:20px;padding:18px;margin:0 0 14px;border:1px solid #2e4520}
.hero h3{margin:0 0 4px;font-size:22px;line-height:1.15}
.hero p{margin:0 0 12px;color:#b5cba6;font-size:14px}
.hero button{background:var(--acc);border-color:var(--acc);color:#1a1205;font-weight:700;width:100%}
.bar{position:sticky;top:58px;z-index:4;background:var(--bg);display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:6px;padding:6px 0 10px}
.rest{position:fixed;left:12px;right:12px;bottom:calc(74px + env(safe-area-inset-bottom));z-index:7;max-width:616px;margin:0 auto;background:#13210c;color:#f2efe8;border-radius:16px;padding:10px 12px;display:none;align-items:center;gap:10px;box-shadow:0 8px 24px rgba(0,0,0,.3)}
.rest.on{display:flex}
.rest b{font-size:28px;font-variant-numeric:tabular-nums;flex:1;min-width:3.4em}
@media(max-width:420px){.rest>span{display:none}.rest button{padding:0 9px}}
.rest button{background:#2a4019;border-color:#2a4019;color:#f2efe8;min-height:40px;padding:0 12px}
.tabs{display:flex;gap:6px;overflow-x:auto;padding:2px 0 8px;scroll-snap-type:x proximity}
.tabs button{flex:none;min-height:36px;border-radius:10px;font-size:13px;padding:0 10px;display:flex;align-items:center;gap:6px;scroll-snap-align:center;max-width:70vw;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.tabs button i{font-style:normal;font-size:12px;color:var(--mut);background:var(--bg);border-radius:99px;padding:0 6px}
.tabs button.on{background:var(--ink);color:var(--bg);border-color:var(--ink)}.tabs button.on i{background:var(--acc);color:#1a1205}
.tabs button.full i{background:var(--ok);color:#fff}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;margin:0 0 12px;overflow:hidden}
.card .hd{display:flex;align-items:center;gap:8px;padding:10px 12px 6px}
.card .hd b{flex:1;font-size:17px;color:var(--acc2);cursor:pointer}
.card .hd button{min-height:36px;width:36px;padding:0}
.cal{display:grid;grid-template-columns:repeat(7,minmax(0,1fr));gap:4px;margin:0 0 12px}
.cal .h{font-size:12px;color:var(--mut);text-align:center}
.cal button{min-height:44px;padding:2px;border-radius:10px;font-size:15px}
.cal button.has{background:var(--acc);border-color:var(--acc);color:#1a1205;font-weight:700}
.cal button.sel{outline:3px solid var(--ink);outline-offset:-1px}
.cal button.today{border-color:var(--ink)}
.cal .out{visibility:hidden}
.mnav{display:flex;align-items:center;justify-content:space-between;margin:0 0 8px}
.mnav b{font-size:18px}
.stats{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:8px;margin:0 0 14px}
.stats div{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:10px 12px}
.stats b{display:block;font-size:clamp(19px,5.5vw,26px);font-weight:800;line-height:1.15;white-space:nowrap}
.stats small{color:var(--mut);font-size:12px}
.fig{position:relative;height:250px;background:var(--card);border:1px solid var(--line);border-radius:16px;margin:0 0 6px;color:var(--ink)}
.fig>svg{position:absolute;inset:0;width:100%;height:100%}
.legend{display:flex;gap:14px;font-size:13px;color:var(--mut);margin:0 4px 14px;flex-wrap:wrap}
.legend i{display:inline-block;width:12px;height:12px;border-radius:3px;vertical-align:-1px;margin-right:5px}
.wl{padding:8px 14px;border-top:1px solid var(--line);font-size:14px;display:flex;justify-content:space-between;gap:10px}
.wl span:last-child{white-space:nowrap;color:var(--mut)}
.pr{color:var(--acc2);font-weight:700;font-size:12px}
textarea{min-height:110px;font-size:13px}
.kp{position:fixed;left:0;right:0;bottom:0;z-index:9;max-width:400px;margin:0 auto;background:var(--card);color:var(--ink);border:1px solid var(--line);border-bottom:0;border-radius:18px 18px 0 0;padding:6px 10px calc(8px + env(safe-area-inset-bottom));display:none;box-shadow:0 -4px 18px rgba(20,40,10,.18)}
.kp.on{display:block}
.kph{display:flex;align-items:center;gap:6px;margin:0 0 5px;font-size:12px;color:var(--mut)}.kph span{flex:1;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.kph button{min-height:30px;padding:0 8px;font-size:13px;background:none;border:0;color:var(--ink)}.kph .sg{background:var(--pill);border-radius:8px;padding:0 10px;font-weight:700}
.kpg{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:5px}
.kpg button{min-height:42px;padding:0;font-size:19px;font-weight:600;background:#fff;border:1px solid var(--line);color:var(--ink);border-radius:10px;box-shadow:0 1px 0 var(--line)}
.kpg .fn{font-size:15px;background:var(--pill);border-color:var(--pill)}.kpg .fn small{display:block;font-size:10px;font-weight:400;color:var(--mut);line-height:1}
.kpg .okk{background:var(--acc);border-color:var(--acc);color:#0d1a05;font-size:14px;font-weight:800;padding:0 4px;white-space:nowrap;box-shadow:none}
body.kpon{padding-bottom:250px}body.kpon .rest{bottom:auto;top:calc(62px + env(safe-area-inset-top));padding:6px 10px}body.kpon .rest b{font-size:22px}
.big{display:flex;align-items:center;gap:12px;width:100%;min-height:64px;border-radius:16px;margin:0 0 6px;padding:0 16px;background:var(--card);border:2px dashed var(--line);color:var(--ink)}
.big b{font-size:clamp(34px,11vw,46px);font-weight:800;font-variant-numeric:tabular-nums;flex:1;text-align:center;line-height:1}
.big .ic{font-size:18px;width:28px}.big small{font-size:13px;width:44px;text-align:right;color:var(--mut)}
.big.run{background:#5bb543;border:2px solid #5bb543;color:#0f1a0b}.big.run small{color:#0f1a0b}
.tot2{display:flex;justify-content:space-between;margin:0 4px 8px;font-size:13px;color:var(--mut)}.tot2 b{color:var(--ink)}
.ent{display:grid;grid-template-columns:minmax(0,1fr) auto minmax(0,1fr) 50px;gap:8px;align-items:center;padding:4px 10px 8px;background:color-mix(in srgb,var(--ink) 5%,var(--card))}
.ent>span{font-size:18px;color:var(--mut)}
.ent .fld{min-height:46px;border-radius:12px;font-size:20px;font-weight:600;text-align:left;padding:0 14px;background:var(--card);font-variant-numeric:tabular-nums}
.ent .fld i{font-style:normal;font-weight:400;color:var(--mut)}
.ent .fld.on{border:2px solid var(--acc);background:color-mix(in srgb,var(--acc) 12%,var(--card))}
.addb{min-height:46px;width:50px;padding:0;font-size:24px;border:2px solid var(--ink);border-radius:12px;background:var(--card)}
.addb.ed{background:var(--ok);border-color:var(--ok);color:#fff}
.ecw{padding:0 10px 10px;background:color-mix(in srgb,var(--ink) 5%,var(--card))}
.ecw textarea{min-height:44px;height:44px;resize:none;font-size:16px;padding:10px 12px;line-height:1.3}
.dh{display:flex;justify-content:space-between;gap:8px;padding:8px 14px;font-size:14px;color:var(--mut);background:color-mix(in srgb,var(--ink) 4%,var(--card));border-top:1px solid var(--line)}
.dh.old{margin-top:6px}
.lg{display:grid;grid-template-columns:auto minmax(0,1fr) auto;column-gap:8px;padding:10px 14px;border-top:1px solid var(--line);font-size:17px;font-variant-numeric:tabular-nums}
.lg.tap{cursor:pointer}.lg.sel{background:color-mix(in srgb,var(--acc) 14%,transparent)}
.lg .n{color:var(--mut)}.lg .rr{color:var(--mut);font-size:14px;align-self:center;white-space:nowrap}.lg .rr.neg{color:var(--bad)}
.lg small{grid-column:2/4;font-size:14px;color:var(--acc2)}
.dh.old~.lg{font-size:15px;color:var(--mut)}
#modal{position:fixed;inset:0;z-index:20;background:rgba(0,0,0,.5);display:none;align-items:flex-end;justify-content:center;padding:12px}
#modal.on{display:flex}
#mbox{background:var(--bg);border-radius:20px;padding:16px;width:100%;max-width:520px;display:grid;gap:10px;max-height:88vh;overflow:auto}
#mbox p{margin:0}#mbox h3{margin:0;font-size:19px}
.acts{display:flex;gap:8px;justify-content:flex-end;flex-wrap:wrap}
.hrb{min-height:40px;padding:0 12px;border-radius:99px;font-weight:800;font-variant-numeric:tabular-nums;color:var(--mut);white-space:nowrap}.hrb.on{background:#d23b3b;border-color:#d23b3b;color:#fff}.hrb.busy{opacity:.6}
.lg small.hr{color:light-dark(#b52a2a,#ff8a8a)}em.hrt{font-style:normal;color:light-dark(#b52a2a,#ff8a8a);white-space:nowrap}
.sgw{padding:0 10px 10px;background:color-mix(in srgb,var(--ink) 5%,var(--card))}.sgo{width:100%;min-height:46px;font-weight:700;font-variant-numeric:tabular-nums}.sgo.on{background:#d23b3b;border-color:#d23b3b;color:#fff}
.z{display:inline-block;border-radius:6px;padding:0 5px;font-weight:700;font-style:normal;line-height:1.35}.z1{background:#1f8a4c;color:#fff}.z2{background:#f2c230;color:#1a1205}.z3{background:#d23b3b;color:#fff}.z4{background:#f07a1c;color:#1a1205}
.hrb.on.z1,.sgo.on.z1{background:#1f8a4c;border-color:#1f8a4c;color:#fff}.hrb.on.z2,.sgo.on.z2{background:#f2c230;border-color:#f2c230;color:#1a1205}.hrb.on.z3,.sgo.on.z3{background:#d23b3b;border-color:#d23b3b;color:#fff}.hrb.on.z4,.sgo.on.z4{background:#f07a1c;border-color:#f07a1c;color:#1a1205}
#toast{position:fixed;left:50%;top:calc(70px + env(safe-area-inset-top));transform:translateX(-50%);background:var(--ink);color:var(--bg);padding:8px 16px;border-radius:99px;font-size:14px;opacity:0;transition:opacity .2s;pointer-events:none;z-index:30}
#toast.on{opacity:1}
.st4{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:6px;margin:0 0 10px;text-align:center}
.st4>*{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:8px 4px;min-height:58px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:0}
.st4 b{font-size:clamp(16px,4.6vw,19px);font-weight:800;font-variant-numeric:tabular-nums;line-height:1.2}.st4 small{font-size:11px;color:var(--mut)}
.st4 #tm.run{background:var(--acc);border-color:var(--acc);color:#0d1a05}.st4 #tm.run small{color:#0d1a05}
.exc{display:block;width:100%;text-align:left;background:var(--card);border:1px solid var(--line);border-radius:16px;padding:12px;margin:0 0 10px;min-height:0}
.exh{display:flex;align-items:baseline;gap:8px;margin:0 0 8px}.exh b{flex:1;font-size:15px}.exh small{font-size:12px;color:var(--mut);white-space:nowrap}
.card.on{border:2px solid var(--acc)}
.pls{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:5px}.card .pls{padding:0 12px 10px}
.pl{min-height:0;padding:7px 0 0;border:0;border-radius:10px;background:var(--pill);display:flex;flex-direction:column;align-items:center;gap:6px;overflow:hidden;font-variant-numeric:tabular-nums;font-size:14px;color:var(--ink)}
.pl b{font-size:14px;white-space:nowrap}.pl i{display:block;width:100%;height:5px}.pl.sel{outline:3px solid var(--ink);outline-offset:-3px}
.pl.em{border:1px dashed var(--line);background:none;padding:7px 0 11px;color:var(--mut);text-align:center;justify-content:center}
.z{display:inline-block;border-radius:6px;padding:0 5px;font-weight:700;font-style:normal;line-height:1.35}
.z1{background:#1f8a4c;color:#fff}.z2{background:#f2c230;color:#1a1205}.z4{background:#f07a1c;color:#1a1205}.z3{background:#d23b3b;color:#fff}
.zleg{display:flex;gap:10px;flex-wrap:wrap;font-size:11px;color:var(--mut);margin:0 4px 12px}.zleg i{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:4px;vertical-align:-1px}

:root[data-skin=blue]{--bg:#dcecfa;--card:#f8fbff;--pill:#cfe4f8;--line:#a6c8e8;--acc:#4a9be8;--acc2:#111111}
:root[data-skin=blue] .hero,:root[data-skin=blue] .rest{background:#0f2236;border-color:#1d3a57}
:root[data-skin=blue] .rest button{background:#1d3a57;border-color:#1d3a57}
body{font-weight:500;-webkit-font-smoothing:antialiased}
header{background:var(--card);box-shadow:0 1px 6px rgba(0,0,0,.08)}
.card,.list,.exc,.stats div,.st4>*{box-shadow:0 1px 2px rgba(0,0,0,.10),0 3px 10px rgba(0,0,0,.06)}
button{font-weight:600;box-shadow:0 1px 2px rgba(0,0,0,.12)}
button.ghost,button:disabled,nav button,.kph button,.exc,.pl,.chips button,.tabs button{box-shadow:none}
input,select,textarea{border-width:1.5px}
.skins{display:flex;gap:6px}.skins button{min-height:38px;padding:0 12px;border-radius:99px;display:flex;align-items:center;gap:6px}.skins button i{width:14px;height:14px;border-radius:99px;display:inline-block;border:1px solid rgba(0,0,0,.2)}.skins button.on{outline:2px solid var(--ink);outline-offset:1px}
</style>
</head>
<body>
<header><button id="back" class="ghost" aria-label="Назад" hidden>‹</button><h1 id="title">Тренировка</h1><span id="hx"></span></header>
<main><p id="note">Загрузка…</p><div id="view"></div></main>
<nav>
<button data-v="train"><b>▶</b>Тренировка</button>
<button data-v="hist"><b>▦</b>История</button>
<button data-v="ex"><b>◎</b>Упражнения</button>
<button data-v="prog"><b>↗</b>Прогресс</button>
<button data-v="data"><b>⇅</b>Данные</button>
</nav>
<div class="rest" id="rest" role="timer"><span>Отдых</span><b id="rt">0:00</b><button id="rm">−15</button><button id="rp">+15</button><button id="rs">Пропустить</button></div>
<div class="kp" id="kp" aria-label="Цифровая клавиатура"><div class="kph"><span id="kpl"></span><button data-k="sign" id="kpsg" class="sg" aria-label="Сменить знак веса">± минус</button><button data-k="hide" aria-label="Скрыть клавиатуру">Скрыть ▾</button></div><div class="kpg">
<button data-k="1">1</button><button data-k="2">2</button><button data-k="3">3</button><button data-k="-" class="fn">−<small id="kpstep"></small></button>
<button data-k="4">4</button><button data-k="5">5</button><button data-k="6">6</button><button data-k="+" class="fn">+</button>
<button data-k="7">7</button><button data-k="8">8</button><button data-k="9">9</button><button data-k="del" class="fn" aria-label="Стереть">⌫</button>
<button data-k=".">,</button><button data-k="0">0</button><button data-k="next" class="fn">Далее</button><button data-k="ok" class="okk">✓ Подход</button></div></div>
<div id="modal" role="dialog" aria-modal="true"><div id="mbox"></div></div>
<div id="toast" role="status"></div>
<script>
{
try{const k=localStorage.getItem('trener-skin');if(k==='blue')document.documentElement.dataset.skin='blue'}catch(e){}
const $=s=>document.querySelector(s),$$=(s,r=document)=>[...r.querySelectorAll(s)];
const esc=v=>String(v??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const pad=n=>String(n).padStart(2,'0');
const ymd=d=>d.getFullYear()+'-'+pad(d.getMonth()+1)+'-'+pad(d.getDate());
const hmOf=ms=>{const d=new Date(ms);return pad(d.getHours())+':'+pad(d.getMinutes())};
const MON=['января','февраля','марта','апреля','мая','июня','июля','августа','сентября','октября','ноября','декабря'];
const MONN=['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь'];
const WD=['вс','пн','вт','ср','чт','пт','сб'];
const nice=ms=>{const d=new Date(ms);return d.getDate()+' '+MON[d.getMonth()]+' '+d.getFullYear()};
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,7);
const fmt=n=>Math.round(n).toLocaleString('ru-RU');
const num=v=>{const n=parseFloat(String(v??'').replace(',','.'));return isFinite(n)?n:0};
const dur=ms=>{const m=Math.max(0,Math.round(ms/60000));return m<60?m+' мин':Math.floor(m/60)+' ч '+pad(m%60)+' мин'};
const clk=ms=>{const s=Math.max(0,Math.floor(ms/1000));const h=Math.floor(s/3600);return (h?h+':'+pad(Math.floor(s%3600/60)):Math.floor(s/60))+':'+pad(s%60)};
const GROUPS=['Грудь','Спина','Плечи','Бицепс','Трицепс','Предплечья','Ноги','Ягодицы','Поясница','Пресс','Махи','Кардио','Другое'];
const S={ex:{},rt:{},wo:{}},loaded={ex:true,rt:true,wo:true};
let view='train',cur=null,stack=[],grp='Все',q='',calM=null,calSel=null,needRender=false;
let restEnd=0,restDone=0,defRest=90,restSaved=0;try{defRest=+localStorage.getItem('trener-rest')||90;restEnd=+localStorage.getItem('trener-restend')||0;if(restEnd<Date.now())restEnd=0;restSaved=restEnd}catch(e){}

/* ---------- хранилище: только в этом браузере ---------- */
const LS='trener-v2',LSB='trener-backup-at',LSC='trener-changed-at';
let lsOk=true;
function lsSave(){try{localStorage.setItem(LS,JSON.stringify(S));localStorage.setItem(LSC,Date.now());lsOk=true}catch(e){lsOk=false;toast('Не сохранилось в телефоне! Сохраните копию в файл.')}}
function lsLoad(){try{const o=JSON.parse(localStorage.getItem(LS)||'null');if(o)for(const k of ['ex','rt','wo'])S[k]=o[k]||{}}catch(e){}
  for(const w of Object.values(S.wo))if(w.end&&!(w.items||[]).some(i=>(i.sets||[]).length)&&w.id!==cur)delete S.wo[w.id]}
function note(t,warn){const n=$('#note');n.textContent=t;n.classList.toggle('warn',!!warn)}
function noteState(){const b=+localStorage.getItem(LSB)||0,c=+localStorage.getItem(LSC)||0,has=Object.keys(S.wo).length;
  if(!lsOk)note('Браузер не даёт сохранять данные. Сохраните копию в файл в разделе «Данные».',true);
  else if(has&&c>b&&Date.now()-b>7*864e5)note(b?'Копия в файл не сохранялась с '+nice(b)+'. Раздел «Данные» → «Сохранить копию в файл».':'Данные хранятся только в этом браузере. Сохраняйте копию в файл: раздел «Данные».',true);
  else note('Данные хранятся в этом браузере на телефоне.')}
let saveT;
function put(k,o){S[k][o.id]=o;clearTimeout(saveT);saveT=setTimeout(lsSave,150)}
function del(k,id){delete S[k][id];clearTimeout(saveT);saveT=setTimeout(lsSave,150)}
window.addEventListener('pagehide',()=>{clearTimeout(saveT);lsSave()});
document.addEventListener('visibilitychange',()=>{if(document.hidden){clearTimeout(saveT);lsSave()}});
window.addEventListener('storage',e=>{if(e.key===LS){lsLoad();soft()}});
function soft(){const a=document.activeElement;if(a&&$('#view').contains(a)&&/INPUT|SELECT|TEXTAREA/.test(a.tagName)){needRender=true;return}if($('#modal').classList.contains('on')){needRender=true;return}render()}
document.addEventListener('focusout',()=>setTimeout(()=>{if(needRender){needRender=false;soft()}},50));

/* ---------- интерфейс ---------- */
let tt;function toast(t){const e=$('#toast');e.textContent=t;e.classList.add('on');clearTimeout(tt);tt=setTimeout(()=>e.classList.remove('on'),2200)}
function modal(html){$('#mbox').innerHTML=html;$('#modal').classList.add('on');noFill()}
function close(){$('#modal').classList.remove('on');if(needRender){needRender=false;render()}}
function ask(html,ok,onOk){modal(html+`<div class="acts"><button id="mno">Отмена</button><button class="pri" id="myes">${esc(ok)}</button></div>`);$('#mno').onclick=close;$('#myes').onclick=()=>{if(onOk()!==false)close()};const f=$('#mbox input');if(f)f.focus()}
const exList=()=>Object.values(S.ex).sort((a,b)=>a.name.localeCompare(b.name,'ru'));
const done=w=>(w.items||[]).flatMap(i=>(i.sets||[]).filter(s=>s.done));
const vol=w=>done(w).reduce((t,s)=>t+Math.max(0,num(s.kg)*num(s.r)),0);
const finished=()=>Object.values(S.wo).filter(w=>w.end&&done(w).length).sort((a,b)=>b.start-a.start);
const active=()=>Object.values(S.wo).filter(w=>!w.end).sort((a,b)=>b.start-a.start)[0];
function prevSets(ex,before){for(const w of finished())if(w.start<before){const it=(w.items||[]).find(i=>i.ex===ex);if(it){const s=it.sets.filter(x=>x.done);if(s.length)return s}}return null}
function exHist(ex){const out=[];for(const w of finished()){const it=(w.items||[]).find(i=>i.ex===ex);if(it){const s=it.sets.filter(x=>x.done);if(s.length)out.push({w,sets:s})}}return out}
function go(v,c,push=true){kp=null;resetEnt();if(push&&(v!==view||c!==cur))stack.push([view,cur]);view=v;cur=c??null;render();window.scrollTo(0,0)}
function tab(v){kp=null;resetEnt();stack=[];view=v;cur=null;render();window.scrollTo(0,0)}
$('#back').onclick=()=>{const p=stack.pop();if(p){view=p[0];cur=p[1]}else view='train';render()};
for(const b of $$('nav button'))b.onclick=()=>tab(b.dataset.v);
$('#modal').onclick=e=>{if(e.target.id==='modal')close()};

function noFill(){for(const i of $$('input:not([type=date]):not([type=time]):not([type=checkbox]):not([type=file]),textarea'))if(!i.dataset.nf){i.dataset.nf=1;i.setAttribute('autocomplete','off');i.setAttribute('data-1p-ignore','');i.setAttribute('data-lpignore','true');if(i.tagName==='INPUT'&&!i.name)i.name='f'+Math.random().toString(36).slice(2,7)}}
function render(){
  const root={train:'train',rt:'train',live:'train',hist:'hist',wo:'hist',ex:'ex',ex1:'ex',prog:'prog',data:'data'}[view];
  for(const b of $$('nav button'))b.classList.toggle('on',b.dataset.v===root);
  $('#back').hidden=!stack.length;noteState();
  ({train:vTrain,rt:vRt,live:vLive,hist:vHist,wo:vWo,ex:vEx,ex1:vEx1,prog:vProg,data:vData})[view]($('#view'));
  paintRest();paintKp();paintHr();noFill();
}

/* ---------- выбор упражнения ---------- */
function pick(onPick,title){
  let fq='',fg='Все';
  const draw=()=>{
    const all=exList(),list=all.filter(e=>(fg==='Все'||e.group===fg)&&e.name.toLowerCase().includes(fq.toLowerCase()));
    const gs=['Все',...GROUPS.filter(g=>all.some(e=>e.group===g))];
    modal(`<h3>${esc(title||'Добавить упражнение')}</h3><input id="pq" placeholder="Поиск" value="${esc(fq)}"><div class="chips">${gs.map(g=>`<button data-g="${g}" class="${g===fg?'on':''}">${g}</button>`).join('')}</div>`+
    (list.length?`<div class="list">${list.map(e=>`<div class="row tap" data-p="${esc(e.id)}"><div class="grow"><b>${esc(e.name)}</b><small>${esc(e.group)}</small></div><span class="chev">＋</span></div>`).join('')}</div>`:`<p class="empty">${all.length?'Ничего не найдено':'Упражнений пока нет — создайте первое ниже'}</p>`)+
    `<h2 style="margin-top:4px">Новое упражнение</h2><input id="pn" placeholder="Название, например «Жим лёжа»" value="${esc(fq)}" maxlength="60"><select id="pg">${GROUPS.map(g=>`<option${g===(fg==='Все'?'Ноги':fg)?' selected':''}>${g}</option>`).join('')}</select><div class="acts"><button id="pc">Закрыть</button><button class="pri" id="pm">Создать и добавить</button></div>`);
    const pq=$('#pq');pq.oninput=()=>{fq=pq.value;const p=pq.selectionStart;draw();const n=$('#pq');n.focus();n.setSelectionRange(p,p)};
    for(const b of $$('#mbox [data-g]'))b.onclick=()=>{fg=b.dataset.g;draw()};
    for(const r of $$('#mbox [data-p]'))r.onclick=()=>{close();onPick(r.dataset.p)};
    $('#pc').onclick=close;
    $('#pm').onclick=()=>{const n=$('#pn').value.trim();if(!n){toast('Введите название');$('#pn').focus();return}const o={id:uid(),name:n,group:$('#pg').value};put('ex',o);close();onPick(o.id)};
  };draw();
}

/* ---------- Тренировка ---------- */
function starter(){
  if(Object.keys(S.ex).length||Object.keys(S.rt).length||Object.keys(S.wo).length)return '';
  return `<div class="list"><div class="row"><div class="grow"><b>Перенести данные из основного дневника?</b><small>В основном дневнике: «Данные» → «Полная копия» → «Копировать». Здесь: «Данные» → вставить текст или загрузить файл копии.</small></div></div><div class="row"><button class="pri" id="seed">Открыть «Данные»</button></div></div>`;
}
const exName=id=>S.ex[id]?S.ex[id].name:(loaded.ex?'Удалённое упражнение':'загружаю…');
function startWorkout(rt){
  if(active()){toast('Сначала завершите текущую тренировку');go('live',active().id);return}
  const now=Date.now();const items=rt?(rt.items||[]).filter(i=>S.ex[i.ex]).map(i=>({ex:i.ex,n:Math.max(i.n||3,1),sets:[]})):[];
  const w={id:uid(),name:rt?rt.name:'Тренировка',rt:rt?rt.id:null,start:now,end:null,tAcc:0,tRun:null,items};liveTab=0;resetEnt();put('wo',w);go('live',w.id);
}
function vTrain(V){
  $('#title').textContent='Тренировка';
  const a=active(),rts=Object.values(S.rt).sort((x,y)=>x.name.localeCompare(y.name,'ru'));
  V.innerHTML=starter()+(a?`<div class="hero"><h3>Идёт: ${esc(a.name)}</h3><p>Начата в ${hmOf(a.start)} · ${a.tRun?'время идёт · ':''}${done(a).length} подх. · ${fmt(vol(a))} кг</p><button id="cont">Продолжить тренировку</button></div>`:
  `<div class="hero"><h3>Готовы к тренировке?</h3><p>Выберите шаблон ниже или начните пустую и добавляйте упражнения по ходу.</p><button id="empty">Начать пустую тренировку</button></div>`)+
  `<h2>Мои шаблоны тренировок</h2>`+(rts.length?`<div class="list">${rts.map(r=>{const n=r.items||[];return `<div class="row"><div class="grow tap" data-r="${esc(r.id)}" style="cursor:pointer"><b>${esc(r.name)}</b><small>${n.length?esc(n.slice(0,3).map(i=>exName(i.ex)).join(', '))+(n.length>3?' и ещё '+(n.length-3):''):'нет упражнений'}</small></div><button class="pri" data-s="${esc(r.id)}">▶ Начать</button></div>`}).join('')}</div>`:`<p class="empty">Шаблонов пока нет. Создайте свой: например «Понедельник — ноги».</p>`)+
  `<button class="wide" id="newrt">＋ Создать шаблон тренировки</button>`;
  const s=$('#seed');if(s)s.onclick=()=>tab('data');
  if(a)$('#cont').onclick=()=>go('live',a.id);else $('#empty').onclick=()=>startWorkout(null);
  for(const r of $$('[data-r]',V))r.onclick=()=>go('rt',r.dataset.r);
  for(const b of $$('[data-s]',V))b.onclick=()=>startWorkout(S.rt[b.dataset.s]);
  $('#newrt').onclick=()=>ask(`<h3>Новый шаблон</h3><input id="mi" placeholder="Название, например «Понедельник — ноги»" maxlength="60">`,'Создать',()=>{const n=$('#mi').value.trim();if(!n)return false;const o={id:uid(),name:n,items:[]};put('rt',o);setTimeout(()=>go('rt',o.id))});
}
function vRt(V){
  const r=S.rt[cur];if(!r){tab('train');return}
  $('#title').textContent=r.name;const it=r.items||[];
  const save=items=>{put('rt',{...r,items});render()};
  V.innerHTML=(it.length?`<div class="list">${it.map((i,k)=>`<div class="row"><div class="grow"><b>${esc(exName(i.ex))}</b><small>${esc((S.ex[i.ex]||{}).group||'')}</small></div><select data-n="${k}" aria-label="Подходов" style="width:auto;min-height:40px;padding:4px 8px">${[1,2,3,4,5,6,7,8,10].map(n=>`<option value="${n}"${n===(i.n||3)?' selected':''}>${n} подх.</option>`).join('')}</select><button data-u="${k}" aria-label="Выше"${k?'':' disabled'}>↑</button><button data-x="${k}" aria-label="Убрать">✕</button></div>`).join('')}</div>`:`<p class="empty">В шаблоне пока нет упражнений.</p>`)+
  `<div class="btns"><button id="add">＋ Добавить упражнение</button><button class="pri" id="go"${it.length?'':' disabled'}>▶ Начать тренировку</button></div><h2>Шаблон</h2><div class="btns"><button id="ren">Переименовать</button><button class="ghost" id="rm">Удалить шаблон</button></div>`;
  for(const s of $$('[data-n]',V))s.onchange=()=>{const a=it.map(x=>({...x}));a[+s.dataset.n].n=+s.value;save(a)};
  for(const b of $$('[data-u]',V))b.onclick=()=>{const a=[...it],k=+b.dataset.u;[a[k-1],a[k]]=[a[k],a[k-1]];save(a)};
  for(const b of $$('[data-x]',V))b.onclick=()=>{const a=[...it];a.splice(+b.dataset.x,1);save(a)};
  $('#add').onclick=()=>pick(id=>save([...it,{ex:id,n:3}]),'Добавить в шаблон');
  $('#go').onclick=()=>startWorkout(S.rt[r.id]);
  $('#ren').onclick=()=>ask(`<h3>Название шаблона</h3><input id="mi" value="${esc(r.name)}" maxlength="60">`,'Сохранить',()=>{const n=$('#mi').value.trim();if(!n)return false;put('rt',{...r,name:n});render()});
  $('#rm').onclick=()=>ask(`<p>Удалить шаблон «${esc(r.name)}»? Прошлые тренировки и упражнения останутся.</p>`,'Удалить',()=>{del('rt',r.id);setTimeout(()=>tab('train'))});
}

/* ---------- живая тренировка и правка прошлой ---------- */
let liveTab=0,kp=null,ent={r:'',kg:'',c:'',edit:-1};
const tval=w=>(w.tAcc||0)+(w.tRun?Date.now()-w.tRun:0);
const sv=s=>Math.max(0,num(s.kg)*num(s.r));
const mn=v=>String(v??'').replace('-','−');
function resetEnt(){ent={r:'',kg:'',c:'',edit:-1}}
function phOf(w,it){const L=it.sets.filter(s=>s.done);if(ent.edit<0&&L.length)return L[L.length-1];const p=prevSets(it.ex,w.start);if(p)return p[Math.min(L.length,p.length-1)];return null}
function norm(w){if(!(w.items||[]).some(i=>i.sets.some(s=>!s.done)))return w;const n={...w,items:w.items.map(i=>({...i,n:Math.max(i.n||0,i.sets.length),sets:i.sets.filter(s=>s.done)}))};put('wo',n);return n}
function vLive(V){
  let w=S.wo[cur];if(!w){tab('train');return}
  w=norm(w);const live=!w.end;$('#title').textContent=w.name;
  const items=w.items||[];liveTab=Math.max(0,Math.min(liveTab,items.length-1));const k=liveTab,it=items[k];
  const cl=()=>{const x=S.wo[w.id]||w;return {...x,items:(x.items||[]).map(i=>({...i,sets:i.sets.map(s=>({...s}))}))}};
  const pills=(x,i)=>{const L=x.sets,t=Math.max(x.n||0,L.length),p=prevSets(x.ex,w.start)||[],a=i===k;let h='';
    for(let j=0;j<t;j++){const st=L[j];if(st){const pk=st.hr?Math.max(num(st.hr.a),num(st.hr.m),num(st.hr.e),num(st.hr.mx)):0;const tg=a?'button':'span';h+=`<${tg} class="pl${a&&ent.edit===j?' sel':''}"${a?` data-e="${j}" aria-label="Подход ${j+1}: ${esc(mn(st.kg))} кг × ${esc(st.r)}, изменить"`:''}><b>${esc(mn(st.kg))}×${esc(st.r)}</b><i class="${pk?zc(pk):''}"></i></${tg}>`}else{const q=p.length?p[Math.min(j,p.length-1)]:null;h+=`<span class="pl em">${q?esc(mn(q.kg))+'×'+esc(q.r):'—'}</span>`}}
    return t?`<div class="pls">${h}</div>`:''};
  const mini=(x,i)=>{const d=x.sets.length,t=Math.max(x.n||0,d);return `<button class="exc" data-tab="${i}"><span class="exh"><b>${esc((S.ex[x.ex]||{name:'Удалённое'}).name)}</b><small>${d} из ${t}${d?' · '+fmt(x.sets.reduce((a,q)=>a+sv(q),0))+' кг':''}</small></span>${pills(x,i)}</button>`};
  let card='';
  if(it){const e=S.ex[it.ex]||{name:'Удалённое упражнение'};const ph=phOf(w,it);const ed=ent.edit>=0;
    const fv=f=>ent[f]!==''?esc(mn(ent[f])):`<i>${ph?esc(mn(ph[f])):(f==='kg'?'Кг':'Повт')}</i>`;const on=f=>kp&&kp.f===f?' on':'';
    const tv=it.sets.reduce((t,s)=>t+sv(s),0);
    const hist=exHist(it.ex).filter(h=>h.w.id!==w.id).slice(0,6);
    const line=(s,j,tapable)=>{const r=num(s.kg)*num(s.r);return `<div class="lg${tapable?' tap':''}${tapable&&ed&&ent.edit===j?' sel':''}"${tapable?` data-e="${j}"`:''}><span class="n">#${j+1}.</span><span class="v">${esc(s.r)} повт × ${esc(mn(s.kg))} кг</span><span class="rr${r<0?' neg':''}">= ${fmt(r).replace('-','−')} кг</span>${s.c?`<small>${esc(s.c)}</small>`:''}${hrTxt(s)}</div>`};
    card=`<div class="card on"><div class="hd"><b data-open="${esc(it.ex)}">${esc(e.name)}</b><button data-ml="-1" aria-label="Сдвинуть влево"${k?'':' disabled'}>←</button><button data-ml="1" aria-label="Сдвинуть вправо"${k<items.length-1?'':' disabled'}>→</button><button data-mx aria-label="Убрать упражнение">✕</button></div>`+pills(it,k)+
    `<div class="ent"><button class="fld${on('r')}" data-f="r" aria-label="Повторы">${fv('r')}</button><span>×</span><button class="fld${on('kg')}" data-f="kg" aria-label="Килограммы">${fv('kg')}</button><button class="addb${ed?' ed':''}" id="add" aria-label="${ed?'Сохранить подход':'Добавить подход'}">${ed?'✓':'＋'}</button></div>`+
    `<div class="ecw"><textarea id="ec" rows="1" placeholder="Комментарий к подходу" maxlength="120" enterkeyhint="done">${esc(ent.c)}</textarea></div>`+
    (live&&!ed&&(HR.on||HR.st)?`<div class="sgw"><button id="sgo" class="sgo${HR.st?' on':''}">${sgoTxt()}</button></div>`:'')+
    (ed?`<div class="btns" style="padding:0 10px"><button id="ecan">Отмена</button><button class="ghost" id="edel">Удалить подход ${ent.edit+1}</button></div>`:'')+
    `<div class="dh"><span>${live?'Сегодня':nice(w.start)}</span><span>${it.sets.length} подх. · ${fmt(tv)} кг</span></div>`+
    (it.sets.length?it.sets.map((s,j)=>line(s,j,true)).join(''):`<p class="empty" style="padding:14px">Введите повторы и вес и нажмите ＋</p>`)+
    hist.map(h=>`<div class="dh old"><span>${nice(h.w.start)}</span><span>${fmt(h.sets.reduce((t,s)=>t+sv(s),0))} кг</span></div>`+h.sets.map((s,j)=>line(s,j,false)).join('')).join('')+
    `</div><div class="btns"><button id="pv"${k?'':' disabled'}>‹ Предыдущее</button><button id="nx"${k<items.length-1?'':' disabled'}>Следующее ›</button></div>`}
  V.innerHTML=(live?`<div class="st4"><button id="tm" class="${w.tRun?'run':''}" aria-label="${w.tRun?'Остановить время':'Запустить время'}"><b id="el">${clk(tval(w))}</b><small>${w.tRun?'❚❚ пауза':'▶ старт'}</small></button><div><b id="bv">${fmt(vol(w))}</b><small>кг всего</small></div><div><b id="bs">${done(w).length}</b><small>подходов</small></div><div><b id="bh">—</b><small>пульс</small></div></div>`:
  `<div class="btns"><input type="date" id="wd" value="${ymd(new Date(w.start))}" aria-label="Дата"><input type="time" id="wt" value="${hmOf(w.start)}" aria-label="Начало" style="max-width:120px"><input inputmode="numeric" id="wm" value="${Math.round(durOf(w)/60000)}" aria-label="Минут" style="max-width:90px"><span style="align-self:center;flex:0;color:var(--mut)">мин</span></div>`)+
  (it?'':`<p class="empty">Добавьте первое упражнение кнопкой «＋ Упражнение».</p>`)+items.map((x,i)=>i===k?card:mini(x,i)).join('')+`<div class="btns"><button data-tab="add">＋ Упражнение</button></div>`+(items.some(x=>x.sets.some(q=>q.hr))?`<p class="zleg">Полоска под подходом — самый высокий пульс: <span><i class="z1"></i>до ${HZ[0]}</span><span><i class="z2"></i>${HZ[0]}–${HZ[1]}</span><span><i class="z4"></i>${HZ[1]}–${HZ[2]}</span><span><i class="z3"></i>выше ${HZ[2]}</span></p>`:'')+
  `<textarea id="wn" placeholder="Заметка ко всей тренировке" style="min-height:60px;margin-bottom:10px">${esc(w.note||'')}</textarea>`+
  (live?`<div class="btns"><button class="pri" id="fin">Завершить тренировку</button></div><div class="btns"><button class="ghost" id="ren">Переименовать</button><button class="ghost" id="cancel">Отменить тренировку</button></div>`:
  `<div class="btns"><button class="pri" id="ok">Готово</button><button class="ghost" id="rmw">Удалить тренировку</button></div>`);
  const at=$('.tabs .on');if(at)at.scrollIntoView({block:'nearest',inline:'center'});
  const addEx=()=>pick(id=>{const n=cl();const p=prevSets(id,w.start);n.items.push({ex:id,n:p?p.length:3,sets:[]});put('wo',n);liveTab=n.items.length-1;resetEnt();kp=null;render()});
  for(const b of $$('[data-tab]',V))b.onclick=()=>{if(b.dataset.tab==='add')addEx();else{liveTab=+b.dataset.tab;kp=null;resetEnt();render();const c=$('.card.on');if(c){c.scrollIntoView({block:'start'});window.scrollBy(0,-70)}}};
  $('#wn').onchange=()=>put('wo',{...cl(),note:$('#wn').value.trim()});
  if(it){
    for(const b of $$('[data-f]',V))b.onclick=()=>{kp={k,f:b.dataset.f,fresh:true};render()};
    $('#add').onclick=()=>addSet();
    const ec=$('#ec');ec.oninput=()=>{ent.c=ec.value};ec.onkeydown=ev=>{if(ev.key==='Enter'){ev.preventDefault();ec.blur()}};ec.onfocus=()=>{if(kp){kp=null;paintKp();for(const f of $$('.fld.on'))f.classList.remove('on')}};
    for(const r of $$('[data-e]',V))r.onclick=()=>{const s=it.sets[+r.dataset.e];ent={r:String(s.r??''),kg:String(s.kg??''),c:s.c||'',edit:+r.dataset.e};kp=null;render();window.scrollTo(0,0)};
    const ecan=$('#ecan');if(ecan)ecan.onclick=()=>{resetEnt();render()};
    const sgo=$('#sgo');if(sgo)sgo.onclick=()=>{HR.st=HR.st?0:Date.now();if(HR.st&&restEnd){restEnd=0;paintRest()}sgo.classList.toggle('on',!!HR.st);sgo.textContent=sgoTxt()};
    const edel=$('#edel');if(edel)edel.onclick=()=>{const j=ent.edit;ask(`<p>Удалить подход ${j+1}?</p>`,'Удалить',()=>{const n=cl();n.items[k].sets.splice(j,1);put('wo',n);resetEnt();needRender=true})};
    $('[data-mx]').onclick=()=>ask(`<p>Убрать «${esc((S.ex[it.ex]||{}).name||'')}» из этой тренировки${it.sets.length?' вместе с '+it.sets.length+' подх.':''}?</p>`,'Убрать',()=>{const n=cl();n.items.splice(k,1);put('wo',n);resetEnt();needRender=true});
    for(const b of $$('[data-ml]',V))b.onclick=()=>{const d=+b.dataset.ml,n=cl();[n.items[k+d],n.items[k]]=[n.items[k],n.items[k+d]];put('wo',n);liveTab=k+d;render()};
    $('[data-open]').onclick=()=>go('ex1',it.ex);
    $('#pv').onclick=()=>{liveTab=k-1;kp=null;resetEnt();render();window.scrollTo(0,0)};$('#nx').onclick=()=>{liveTab=k+1;kp=null;resetEnt();render();window.scrollTo(0,0)};
  }
  if(live){
    $('#tm').onclick=()=>{const n=cl();if(n.tRun){n.tAcc=(n.tAcc||0)+Date.now()-n.tRun;n.tRun=null}else n.tRun=Date.now();put('wo',n);render()};
    $('#fin').onclick=()=>finish(S.wo[w.id]);
    $('#ren').onclick=()=>ask(`<h3>Название тренировки</h3><input id="mi" value="${esc(w.name)}" maxlength="60">`,'Сохранить',()=>{const n=$('#mi').value.trim();if(!n)return false;put('wo',{...cl(),name:n});needRender=true});
    $('#cancel').onclick=()=>ask(`<p>Отменить тренировку? Всё, что внесено в ней, удалится.</p>`,'Отменить тренировку',()=>{del('wo',w.id);restEnd=0;setTimeout(()=>tab('train'))});
  }else{
    const re=()=>{const[y,m,d]=$('#wd').value.split('-').map(Number),[h,mi]=$('#wt').value.split(':').map(Number);if(!y)return;const st=new Date(y,m-1,d,h||0,mi||0).getTime(),du=Math.max(1,num($('#wm').value))*60000;put('wo',{...cl(),start:st,end:st+du,dur:du})};
    for(const i of ['#wd','#wt','#wm'])$(i).onchange=re;
    $('#ok').onclick=()=>{const n=cl();n.items=n.items.filter(i=>i.sets.length);put('wo',n);const p=stack.pop();if(p){view=p[0];cur=p[1]}else view='hist';render()};
    $('#rmw').onclick=()=>ask(`<p>Удалить тренировку от ${nice(w.start)}? Это нельзя отменить.</p>`,'Удалить',()=>{del('wo',w.id);setTimeout(()=>tab('hist'))});
  }
}
function addSet(){const w=S.wo[cur];if(!w)return;const it=w.items[liveTab];if(!it)return;const ph=phOf(w,it);
  const ec=$('#ec');if(ec)ent.c=ec.value.trim();
  const r=ent.r!==''?ent.r:(ph?String(ph.r):''),kg=ent.kg!==''?ent.kg:(ph?String(ph.kg):'');
  if(!num(r)){toast('Введите повторы');kp={k:liveTab,f:'r',fresh:true};render();return}
  const n={...w,items:w.items.map(i=>({...i,sets:i.sets.map(s=>({...s}))}))};const ss=n.items[liveTab].sets;
  const o={r:num(r),kg:kg===''?0:num(kg),c:ent.c||'',done:true};
  if(ent.edit>=0&&ss[ent.edit])ss[ent.edit]={...ss[ent.edit],...o};else{const t0=Date.now(),h=w.end?null:hrSet(w,t0);ss.push({...o,t:t0,...(h?{hr:h}:{})});HR.st=0;if(!w.end){const e=S.ex[it.ex];restEnd=Date.now()+((e&&e.rest)||defRest)*1000}}
  const wasEdit=ent.edit>=0;put('wo',n);resetEnt();if(kp)kp={k:liveTab,f:'r',fresh:true};render();if(!wasEdit)toast('Подход '+ss.length+' записан')}
function paintKp(){const el=$('#kp');const w=view==='live'&&S.wo[cur];const on=!!(kp&&w&&w.items[liveTab]);
  el.classList.toggle('on',on);document.body.classList.toggle('kpon',on);if(!on)return;
  $('#kpl').textContent=(kp.f==='kg'?'Вес, кг':'Повторы')+' · '+((S.ex[w.items[liveTab].ex]||{}).name||'');
  $('#kpstep').textContent=kp.f==='kg'?'±2,5':'±1';$('#kpsg').hidden=kp.f!=='kg'}
function kpKey(key){const w=S.wo[cur];if(!w||!kp)return;const it=w.items[liveTab];if(!it)return;
  if(key==='hide'){kp=null;render();return}
  if(key==='next'){kp={...kp,f:kp.f==='r'?'kg':'r',fresh:true};render();return}
  if(key==='ok'){addSet();return}
  let v=String(ent[kp.f]??'');
  if(key==='sign'){if(kp.f!=='kg')return;if(v===''){const ph=phOf(w,it);v=ph?String(ph.kg):''}v=v.startsWith('-')?v.slice(1):'-'+v}
  else if(key==='del'){v=kp.fresh?'':v.slice(0,-1)}
  else if(key==='+'||key==='-'){const ph=phOf(w,it);const base=v!==''?num(v):(ph?num(ph[kp.f]):0);const st=kp.f==='kg'?2.5:1;const nv=Math.round((base+(key==='+'?st:-st))*100)/100;v=String(kp.f==='kg'?nv:Math.max(0,nv))}
  else if(key==='.'){if(kp.f!=='kg')return;if(kp.fresh||v==='')v='0';else if(v==='-')v='-0';if(!v.includes('.'))v+='.'}
  else{const neg=v.startsWith('-');v=kp.fresh||v==='0'||v==='-0'?(neg?'-':'')+key:v+key;if(v.replace(/[.-]/g,'').length>5)return}
  kp.fresh=false;ent[kp.f]=v;render()}
$('#kp').onclick=e=>{const b=e.target.closest('[data-k]');if(b)kpKey(b.dataset.k)};
document.addEventListener('keydown',e=>{if(!kp||e.metaKey||e.ctrlKey||e.altKey)return;const a=document.activeElement;if(a&&/INPUT|TEXTAREA|SELECT/.test(a.tagName))return;const m={'Backspace':'del','Enter':'ok','Tab':'next','Escape':'hide','-':'sign',',':'.','.':'.','ArrowUp':'+','ArrowDown':'-'}[e.key]||(/^[0-9]$/.test(e.key)?e.key:null);if(m){e.preventDefault();kpKey(m)}});
function finish(w){
  const tv=tval(w);const n={...w,items:(w.items||[]).map(i=>({...i,sets:i.sets.filter(s=>s.done||num(s.r)).map(s=>({...s,done:true}))})).filter(i=>i.sets.length),end:Date.now(),tAcc:tv,tRun:null,dur:tv>0?tv:null};
  if(!n.items.length){ask('<p>В тренировке нет ни одного подхода. Удалить её?</p>','Удалить',()=>{del('wo',w.id);restEnd=0;setTimeout(()=>tab('train'))});return}
  const prs=records(n);const rt=w.rt&&S.rt[w.rt];
  ask(`<h3>Завершить тренировку?</h3><div class="stats"><div><b>${n.dur?dur(n.dur):'—'}</b><small>${n.dur?'время по секундомеру':'секундомер не запускали'}</small></div><div><b>${fmt(vol(n))}</b><small>кг объём</small></div><div><b>${done(n).length}</b><small>подходов</small></div></div>`+
  (prs.length?`<p><b>Новые рекорды:</b> ${prs.map(esc).join(', ')}</p>`:'')+
  (rt?`<label style="display:flex;gap:8px;align-items:center"><input type="checkbox" id="upd" style="width:22px;min-height:22px"> Обновить шаблон «${esc(rt.name)}»: число подходов и новые упражнения (остальные упражнения шаблона останутся)</label>`:'')+
  `<p style="font-size:13px;color:var(--mut)">Подходы без повторов не сохранятся, остальные засчитаются.</p>`,'Завершить',()=>{
    if(rt&&$('#upd')&&$('#upd').checked){const ti=(rt.items||[]).map(i=>{const d=n.items.find(x=>x.ex===i.ex);return d?{...i,n:Math.max(d.sets.length,1)}:{...i}});for(const d of n.items)if(!ti.some(i=>i.ex===d.ex))ti.push({ex:d.ex,n:Math.max(d.sets.length,1)});put('rt',{...rt,items:ti})}
    put('wo',n);restEnd=0;stack=[];view='wo';cur=n.id;setTimeout(render)});
}
function records(w){const out=[];for(const it of w.items){const h=exHist(it.ex).filter(x=>x.w.id!==w.id&&x.w.start<w.start);if(!h.length)continue;const pk=Math.max(...h.flatMap(x=>x.sets.map(s=>num(s.kg))));const mk=Math.max(...it.sets.map(s=>num(s.kg)));if(mk>pk)out.push(((S.ex[it.ex]||{}).name||'')+' — '+mk+' кг')}return out}
function paintRest(){if(restEnd!==restSaved){restSaved=restEnd;try{localStorage.setItem('trener-restend',restEnd)}catch(e){}}const b=$('#rest');const left=restEnd-Date.now();if(restEnd&&left<=0){restEnd=0;restDone=Date.now();toast('Отдых окончен');try{navigator.vibrate&&navigator.vibrate([200,100,200])}catch(e){}}b.classList.toggle('on',!!restEnd&&view==='live');if(restEnd)$('#rt').textContent=clk(left+999)}
$('#rm').onclick=()=>{restEnd-=15000;paintRest()};$('#rp').onclick=()=>{restEnd+=15000;paintRest()};$('#rs').onclick=()=>{restEnd=0;restDone=Date.now();paintRest()};
setInterval(()=>{paintRest();paintHr();const g=$('#sgo');if(g){g.textContent=sgoTxt();g.classList.remove('z1','z2','z3','z4');if(HR.st&&HR.on)g.classList.add(zc(HR.bpm))}const bh=$('#bh');if(bh){const f=HR.on&&Date.now()-HR.last<6000,t=f?String(HR.bpm):'—';if(bh.textContent!==t){bh.textContent=t;bh.className=f?'z '+zc(HR.bpm):''}}const e=$('#el');if(e&&view==='live'){const w=S.wo[cur];if(w&&!w.end)e.textContent=clk(tval(w))}},500);

/* ---------- пульс по Bluetooth ---------- */
let HZ=[110,140,150];try{const z=JSON.parse(localStorage.getItem('trener-hrz')||'null');if(z&&z.length===3)HZ=z}catch(e){}
const zc=v=>{v=num(v);return v<=0?'':v<HZ[0]?'z1':v<HZ[1]?'z2':v<=HZ[2]?'z4':'z3'};
const zv=v=>`<b class="z ${zc(v)}">${esc(v)}</b>`;
const HR={dev:null,ch:null,bpm:0,last:0,on:false,busy:false,want:false,buf:[],st:0};let hrTry=0;
const zb=v=>num(v)>0?`<b class="z ${zc(v)}">${esc(v)}</b>`:esc(v);
const hrTxt=s=>s.hr?`<small class="hr">♥ ${zb(s.hr.a)} → ${zb(s.hr.m)} → ${zb(s.hr.e)}${num(s.hr.mx)>Math.max(num(s.hr.a),num(s.hr.m),num(s.hr.e))?' · макс '+zb(s.hr.mx):''}${s.hr.est?' ≈':''}</small>`:'';
const hrIn=s=>s.hr?' <em class="hrt">♥ '+zv(s.hr.a)+' → '+zv(s.hr.m)+' → '+zv(s.hr.e)+(s.hr.est?' ≈':'')+'</em>':'';
const sgoTxt=()=>HR.st?'● Подход идёт '+clk(Date.now()-HR.st)+(HR.on?' · ♥ '+HR.bpm:'')+' · отменить':'▶ Начинаю подход';
function paintHr(){const x=$('#hx');if(!x)return;let b=$('#hrb');if(!b){x.innerHTML='<button id="hrb" class="hrb" aria-label="Пульс">♥</button>';b=$('#hrb');b.onclick=hrMenu}
  const fresh=HR.on&&Date.now()-HR.last<6000;const t=HR.busy?'♥ …':HR.on?'♥ '+(fresh?HR.bpm:'—'):'♥';if(b.textContent!==t)b.textContent=t;b.className='hrb'+(HR.on?' on':'')+(HR.busy?' busy':'')+(fresh?' '+zc(HR.bpm):'')}
function hrPush(v){const t=Date.now();if(!HR.on){HR.on=true;HR.busy=false;HR.want=true;hrTry=0;toast('Пульс идёт: '+v);soft()}HR.bpm=v;HR.last=t;HR.buf.push([t,v]);while(HR.buf.length&&HR.buf[0][0]<t-4*3600e3)HR.buf.shift();paintHr()}
function hrParse(e){const v=e.target.value;if(!v||v.byteLength<2)return;const f=v.getUint8(0);const b=(f&1)&&v.byteLength>2?v.getUint16(1,true):v.getUint8(1);if(b>0)hrPush(b)}
function hrHelp(){modal(`<h3>Пульс по Bluetooth</h3><p>Этот браузер не умеет подключать пульсометры. На iPhone откройте эту страницу в браузере <b>Bluefy</b>, на компьютере — в Chrome или Edge.</p><p>На часах Garmin включите трансляцию: долгое нажатие на LIGHT → «Трансляция пульса». Подойдёт и нагрудный датчик с Bluetooth.</p><div class="acts"><button class="pri" id="hrc">Понятно</button></div>`);$('#hrc').onclick=close}
function hrErr(e){const n=e&&e.name||'',m=e&&e.message||String(e);modal(`<h3>Не удалось подключить пульс</h3><p>${n==='SecurityError'||n==='NotAllowedError'?'Браузер не разрешил этой странице доступ к Bluetooth.':'Проверьте, что на часах включена «Трансляция пульса» и они рядом с телефоном, и попробуйте ещё раз.'}</p><p style="font-size:13px;color:var(--mut)">${esc(n+': '+m)}</p><div class="acts"><button class="pri" id="hrc">Понятно</button></div>`);$('#hrc').onclick=close}
let wl=null;async function wake(on){try{if(on&&!wl&&navigator.wakeLock&&!document.hidden){wl=await navigator.wakeLock.request('screen');wl.addEventListener('release',()=>{wl=null})}else if(!on&&wl){wl.release();wl=null}}catch(e){}}
document.addEventListener('visibilitychange',()=>{if(document.hidden)return;if(HR.on||HR.want)wake(true);if(HR.want&&!HR.on&&!HR.busy&&HR.dev){hrTry=0;toast('Переподключаю пульс…');hrConnect(true)}});
function hrLost(){const was=HR.on;HR.on=false;HR.ch=null;paintHr();if(was)soft();if(HR.want&&hrTry<6){hrTry++;toast('Пульс пропал — переподключаюсь…');setTimeout(()=>{if(!HR.on&&HR.want)hrConnect(true)},2500)}}
async function hrConnect(auto){
  if(!navigator.bluetooth){hrHelp();return}if(HR.busy)return;HR.busy=true;HR.step='выбор устройства';paintHr();const my=HR.att=(HR.att||0)+1;
  const to=(p,n)=>{HR.step=n;toast(n+'…');return Promise.race([p,new Promise((_,r)=>setTimeout(()=>r(Object.assign(new Error('нет ответа на шаге «'+n+'»'),{name:'TimeoutError'})),15000))])};
  try{
    if(!HR.dev){const d=await navigator.bluetooth.requestDevice({filters:[{services:['heart_rate']}]});d.addEventListener('gattserverdisconnected',hrLost);HR.dev=d}
    const srv=await to(HR.dev.gatt.connect(),'Соединяюсь с '+(HR.dev.name||'часами'));
    const svc=await to(srv.getPrimaryService('heart_rate'),'Ищу сервис пульса');
    const ch=await to(svc.getCharacteristic('heart_rate_measurement'),'Открываю пульс');
    if(my!==HR.att)return;HR.ch=ch;ch.addEventListener('characteristicvaluechanged',hrParse);
    await to(ch.startNotifications(),'Включаю передачу пульса');
    if(my!==HR.att)return;HR.on=true;HR.want=true;hrTry=0;wake(true);toast('Пульс подключён: '+(HR.dev.name||'датчик'));soft();
  }catch(e){if(my!==HR.att||HR.on)return;HR.on=false;if(e&&e.name==='TimeoutError'){try{HR.dev.gatt.disconnect()}catch(x){}HR.dev=null}if(!(e&&e.name==='NotFoundError')&&!auto)hrErr(e)}finally{if(my===HR.att){HR.busy=false;paintHr()}}
}
function hrMenu(){if(HR.busy){modal(`<h3>Подключаю пульс…</h3><p>Сейчас: ${esc(HR.step||'')}</p><p style="font-size:14px;color:var(--mut)">Если зависло, отмените и попробуйте снова: на часах выключите и снова включите «Трансляцию пульса».</p><div class="acts"><button id="hrx">Отменить</button><button class="pri" id="hrc">Ждать</button></div>`);$('#hrc').onclick=close;$('#hrx').onclick=()=>{HR.att=(HR.att||0)+1;HR.busy=false;HR.want=false;try{HR.dev.gatt.disconnect()}catch(e){}HR.dev=null;close();paintHr()};return}if(!HR.on){hrConnect();return}
  modal(`<h3>Пульсометр</h3><p>${esc(HR.dev&&HR.dev.name||'Датчик')} · сейчас <b>${HR.bpm||'—'}</b> уд/мин</p><p style="font-size:14px;color:var(--mut)">Пульс записывается в каждый подход: в начале, середине и конце. Для точного начала нажмите «▶ Начинаю подход» перед подходом. Если не нажать, началом считается конец отдыха, но не раньше чем за минуту до записи подхода, и рядом с пульсом будет «≈».</p><div class="acts"><button id="hrx">Отключить</button><button class="pri" id="hrc">Закрыть</button></div>`);
  $('#hrc').onclick=close;$('#hrx').onclick=()=>{HR.want=false;HR.on=false;try{HR.dev.gatt.disconnect()}catch(e){}HR.dev=null;HR.st=0;wake(false);close();render()}}
function hrSet(w,end){if(!HR.buf.length)return null;let st=HR.st,est=!st||st>=end-3000;
  if(est){let prev=0;for(const i of w.items||[])for(const s of i.sets)if(s.t&&s.t<end)prev=Math.max(prev,s.t);st=Math.max(end-60000,restDone||0,prev?prev+10000:0);if(end-st<15000)st=end-15000}
  const p=HR.buf.filter(x=>x[0]>=st-3000&&x[0]<=end+1500);if(p.length<2)return null;
  const at=t=>p.reduce((b,x)=>Math.abs(x[0]-t)<Math.abs(b[0]-t)?x:b)[1];
  const o={a:at(st),m:at((st+end)/2),e:at(end),mx:Math.max(...p.map(x=>x[1])),s:st};if(est)o.est=1;return o}

/* ---------- импорт пульса из файла Garmin (FIT или zip) ---------- */
async function fitFromFile(buf){
  const u=new Uint8Array(buf);
  if(u[0]===0x50&&u[1]===0x4b){
    const dv=new DataView(buf);let e=-1;for(let i=u.length-22;i>=Math.max(0,u.length-70000);i--)if(dv.getUint32(i,true)===0x06054b50){e=i;break}
    if(e<0)throw new Error('Архив повреждён.');
    let p=dv.getUint32(e+16,true);const n=dv.getUint16(e+10,true);
    for(let k=0;k<n;k++){const m=dv.getUint16(p+10,true),cs=dv.getUint32(p+20,true),fl=dv.getUint16(p+28,true),xl=dv.getUint16(p+30,true),cl=dv.getUint16(p+32,true),lo=dv.getUint32(p+42,true);
      const name=new TextDecoder().decode(u.subarray(p+46,p+46+fl));p+=46+fl+xl+cl;
      if(!/\.fit$/i.test(name))continue;
      const ds=lo+30+dv.getUint16(lo+26,true)+dv.getUint16(lo+28,true),raw=u.slice(ds,ds+cs);
      if(m===0)return raw.buffer;if(m!==8)throw new Error('Незнакомое сжатие архива.');
      if(typeof DecompressionStream==='undefined')throw new Error('Браузер не умеет распаковывать zip. Распакуйте архив в «Файлах» и выберите файл .fit.');
      return await new Response(new Blob([raw]).stream().pipeThrough(new DecompressionStream('deflate-raw'))).arrayBuffer()}
    throw new Error('В архиве нет файла .fit.');
  }
  return buf;
}
function fitParse(buf){
  const dv=new DataView(buf),u=new Uint8Array(buf);const hs=u[0];
  if(hs<12||String.fromCharCode(u[8],u[9],u[10],u[11])!=='.FIT')throw new Error('Это не файл тренировки Garmin (.fit или .zip).');
  const end=Math.min(u.length,hs+dv.getUint32(4,true));const defs={},rec=[],sets=[];let p=hs,last=0;const T0=631065600;
  const rd=(o,sz,le,bt)=>{const b=bt&0x1f;if(sz===1)return b===1?dv.getInt8(o):u[o];if(sz===2)return b===3?dv.getInt16(o,le):dv.getUint16(o,le);if(sz===4)return b===5?dv.getInt32(o,le):b===8?dv.getFloat32(o,le):dv.getUint32(o,le);return null};
  const bad=(v,sz,bt)=>v==null||(sz===1&&v===0xff&&(bt&0x1f)!==1)||(sz===2&&v===0xffff)||(sz===4&&v===0xffffffff);
  while(p<end){const h=u[p++];let lt,ts=null;
    if(h&0x80){lt=(h>>5)&3;const off=h&0x1f;ts=(last&~0x1f)+off;if(ts<last)ts+=0x20;last=ts}else lt=h&0xf;
    if(!(h&0x80)&&(h&0x40)){const le=u[p+1]===0,g=dv.getUint16(p+2,le),nf=u[p+4];p+=5;const f=[];for(let i=0;i<nf;i++){f.push([u[p],u[p+1],u[p+2]]);p+=3}
      let dev=0;if(h&0x20){const nd=u[p++];for(let i=0;i<nd;i++){dev+=u[p+1];p+=3}}defs[lt]={le,g,f,dev};continue}
    const d=defs[lt];if(!d)throw new Error('Файл повреждён.');const o={};
    for(const[num,sz,bt]of d.f){const v=rd(p,sz,d.le,bt);if(!bad(v,sz,bt))o[num]=v;p+=sz}p+=d.dev;
    if(o[253]!=null){ts=o[253];last=ts}
    if(d.g===20&&ts!=null&&o[3]!=null&&o[3]>0)rec.push([(ts+T0)*1000,o[3]]);
    else if(d.g===225&&o[6]!=null)sets.push({s:(o[6]+T0)*1000,d:(o[0]||0),r:o[3],kg:o[4]!=null?o[4]/16:null,act:o[5]!==0});
  }
  rec.sort((a,b)=>a[0]-b[0]);
  return {rec,sets:sets.filter(s=>s.act).map(s=>({s:s.s,e:s.s+s.d,r:s.r,kg:s.kg}))};
}
function fitHr(rec,st,end){const p=rec.filter(x=>x[0]>=st-2000&&x[0]<=end+2000);if(p.length<2)return null;
  const at=t=>p.reduce((b,x)=>Math.abs(x[0]-t)<Math.abs(b[0]-t)?x:b)[1];
  return {a:at(st),m:at((st+end)/2),e:at(end),mx:Math.max(...p.map(x=>x[1])),s:st,src:'fit'}}
function fitApply(w,F){
  const list=[];(w.items||[]).forEach((it,i)=>it.sets.forEach((s,j)=>list.push({i,j,t:s.t})));
  const out={n:0,all:list.length,watch:F.sets.length,est:0};const res={};
  const timed=list.filter(x=>x.t).sort((a,b)=>a.t-b.t),used=new Set();
  if(timed.length&&F.sets.length){for(const x of timed){let b=-1,bd=4*60000;F.sets.forEach((s,k)=>{if(used.has(k))return;const dd=Math.abs(s.e-x.t);if(dd<bd){bd=dd;b=k}});if(b>=0){used.add(b);x.ws=F.sets[b]}}}
  else if(!timed.length&&F.sets.length){list.forEach((x,k)=>{if(F.sets[k])x.ws=F.sets[k]})}
  for(const x of list){let h=null;
    if(x.ws)h=fitHr(F.rec,x.ws.s,x.ws.e);
    else if(x.t){h=fitHr(F.rec,x.t-45000,x.t);if(h){h.est=1;out.est++}}
    if(h){res[x.i+'/'+x.j]=h;out.n++}}
  const n={...w,items:(w.items||[]).map((it,i)=>({...it,sets:it.sets.map((s,j)=>res[i+'/'+j]?{...s,hr:res[i+'/'+j]}:s)}))};
  return {w:n,...out};
}
function durOf(w){return w.dur!=null?w.dur:(w.tAcc||(w.end-w.start))}

/* ---------- История ---------- */
function vHist(V){
  $('#title').textContent='История';
  const now=new Date();if(!calM)calM=[now.getFullYear(),now.getMonth()];const[y,m]=calM;
  const F=finished(),by={};for(const w of F)(by[ymd(new Date(w.start))]=by[ymd(new Date(w.start))]||[]).push(w);
  const sh=(new Date(y,m,1).getDay()+6)%7,days=new Date(y,m+1,0).getDate(),td=ymd(now);let cells='';
  for(let i=0;i<sh;i++)cells+='<span class="out"></span>';
  for(let d=1;d<=days;d++){const k=y+'-'+pad(m+1)+'-'+pad(d);cells+=`<button data-d="${k}" class="${by[k]?'has':''}${k===calSel?' sel':''}${k===td?' today':''}" aria-label="${d} ${MON[m]}${by[k]?', тренировка':''}">${d}</button>`}
  const mw=F.filter(w=>{const d=new Date(w.start);return d.getFullYear()===y&&d.getMonth()===m});
  const list=calSel?(by[calSel]||[]):F.slice(0,30);
  V.innerHTML=`<div class="mnav"><button id="mp" aria-label="Предыдущий месяц">‹</button><b>${MONN[m]} ${y}</b><button id="mn" aria-label="Следующий месяц">›</button></div><div class="cal">${['Пн','Вт','Ср','Чт','Пт','Сб','Вс'].map(d=>`<div class="h">${d}</div>`).join('')}${cells}</div>`+
  `<div class="stats"><div><b>${mw.length}</b><small>тренировок</small></div><div><b>${(mw.reduce((t,w)=>t+vol(w),0)/1000).toFixed(1).replace('.',',')} т</b><small>объём за месяц</small></div><div><b>${dur(mw.reduce((t,w)=>t+durOf(w),0))}</b><small>в зале</small></div></div>`+
  `<div class="btns"><button id="past">＋ Внести прошлую тренировку</button>${calSel?'<button class="ghost" id="all">Показать все</button>':''}</div>`+
  `<h2>${calSel?nice(new Date(calSel+'T12:00').getTime()):'Последние тренировки'}</h2>`+
  (list.length?`<div class="list">${list.map(w=>`<div class="row tap" data-w="${esc(w.id)}"><div class="grow"><b>${esc(w.name)}</b><small>${WD[new Date(w.start).getDay()]}, ${nice(w.start)} · ${hmOf(w.start)}${w.dur?' · '+dur(w.dur):''}</small><small>${esc((w.items||[]).map(i=>(S.ex[i.ex]||{}).name).filter(Boolean).join(', '))}</small></div><b style="white-space:nowrap">${fmt(vol(w))} кг</b></div>`).join('')}</div>`:`<p class="empty">${calSel?'В этот день тренировок нет.':'Завершённых тренировок пока нет.'}</p>`);
  $('#mp').onclick=()=>{calM=m?[y,m-1]:[y-1,11];render()};$('#mn').onclick=()=>{calM=m<11?[y,m+1]:[y+1,0];render()};
  for(const b of $$('[data-d]',V))b.onclick=()=>{calSel=calSel===b.dataset.d?null:b.dataset.d;render()};
  const al=$('#all');if(al)al.onclick=()=>{calSel=null;render()};
  for(const r of $$('[data-w]',V))r.onclick=()=>go('wo',r.dataset.w);
  $('#past').onclick=()=>{const d=calSel?new Date(calSel+'T18:00'):new Date(Date.now()-864e5);if(!calSel)d.setHours(18,0,0,0);const st=d.getTime();
    const rts=Object.values(S.rt);const mk=rt=>{const w={id:uid(),name:rt?rt.name:'Тренировка',start:st,end:st+3600000,items:rt?(rt.items||[]).filter(i=>S.ex[i.ex]).map(i=>({ex:i.ex,n:i.n||3,sets:[]})):[]};put('wo',w);liveTab=0;resetEnt();go('live',w.id)};
    if(!rts.length){mk(null);return}
    modal(`<h3>Прошлая тренировка</h3><p>По какому шаблону?</p><div class="list">${rts.map(r=>`<div class="row tap" data-pr="${esc(r.id)}"><div class="grow"><b>${esc(r.name)}</b></div><span class="chev">›</span></div>`).join('')}<div class="row tap" data-pr=""><div class="grow"><b>Без шаблона</b></div><span class="chev">›</span></div></div><div class="acts"><button id="mc">Отмена</button></div>`);
    $('#mc').onclick=close;for(const r of $$('#mbox [data-pr]'))r.onclick=()=>{close();mk(S.rt[r.dataset.pr]||null)};
  };
}
function vWo(V){
  const w=S.wo[cur];if(!w){tab('hist');return}if(!w.end){view='live';render();return}
  $('#title').textContent=w.name;
  V.innerHTML=`<p style="margin:0 4px 10px;color:var(--mut)">${WD[new Date(w.start).getDay()]}, ${nice(w.start)} · ${hmOf(w.start)}</p><div class="stats"><div><b>${w.dur?dur(w.dur):'—'}</b><small>время</small></div><div><b>${fmt(vol(w))}</b><small>кг объём</small></div><div><b>${done(w).length}</b><small>подходов</small></div></div>`+
  (w.items||[]).map(it=>{const e=S.ex[it.ex]||{name:'Удалённое упражнение'};const v=it.sets.reduce((t,s)=>t+Math.max(0,num(s.kg)*num(s.r)),0);return `<div class="list"><div class="row tap" data-e="${esc(it.ex)}"><div class="grow"><b>${esc(e.name)}</b></div><b>${fmt(v)} кг</b></div>${it.sets.map((s,j)=>`<div class="wl"><span>${j+1}. ${esc(s.r)} повт × ${esc(mn(s.kg))} кг${s.c?' <em class="pr">'+esc(s.c)+'</em>':''}${hrIn(s)}</span><span>= ${fmt(num(s.kg)*num(s.r))} кг</span></div>`).join('')}</div>`}).join('')+
  (w.note?`<p style="margin:0 4px 14px">${esc(w.note)}</p>`:'')+`<div class="btns"><button id="fitb">♥ Пульс из файла Garmin</button></div><input type="file" id="fitf" hidden><p style="margin:-6px 4px 14px;font-size:13px;color:var(--mut)">Файл: connect.garmin.com → эта тренировка → ⚙ → «Экспорт оригинала». Подходит zip-архив как есть.</p>`+
  `<div class="btns"><button id="ed">Изменить</button><button id="rep">▶ Повторить</button></div>`+
  ((+localStorage.getItem(LSB)||0)<w.end?`<div class="btns"><button class="pri" id="bk">Сохранить копию дневника в файл</button></div>`:'');
  const bk=$('#bk');if(bk)bk.onclick=()=>doBackup();
  $('#fitb').onclick=()=>$('#fitf').click();
  $('#fitf').onchange=async()=>{const f=$('#fitf').files[0];$('#fitf').value='';if(!f)return;toast('Читаю файл…');
    try{const F=fitParse(await fitFromFile(await f.arrayBuffer()));if(!F.rec.length)throw new Error('В файле нет записи пульса.');
      const a=F.rec[0][0],z=F.rec[F.rec.length-1][0];if(z<w.start-3*3600e3||a>(w.end||Date.now())+3*3600e3)throw new Error('Этот файл от другой тренировки: '+nice(a)+', '+hmOf(a)+'.');
      const R=fitApply(S.wo[w.id]||w,F);put('wo',R.w);
      modal(`<h3>Пульс добавлен</h3><p>Пульс есть у ${R.n} из ${R.all} подходов. Подходов на часах: ${R.watch}.</p>${R.est?`<p style="font-size:14px;color:var(--mut)">Для ${R.est} подх. часы не отметили подход, поэтому пульс взят за 45 секунд до записи в дневнике (значок «≈»).</p>`:''}<div class="acts"><button class="pri" id="hrc">Хорошо</button></div>`);$('#hrc').onclick=()=>{close();render()}}
    catch(e){modal(`<h3>Не получилось</h3><p>${esc(e.message||e)}</p><div class="acts"><button class="pri" id="hrc">Понятно</button></div>`);$('#hrc').onclick=close}};
  for(const r of $$('[data-e]',V))r.onclick=()=>{if(S.ex[r.dataset.e])go('ex1',r.dataset.e)};
  $('#ed').onclick=()=>{liveTab=0;go('live',w.id)};
  $('#rep').onclick=()=>startWorkout({name:w.name,items:(w.items||[]).map(i=>({ex:i.ex,n:i.sets.length}))});
}

/* ---------- Упражнения ---------- */
function vEx(V){
  $('#title').textContent='Упражнения';
  const all=exList(),gs=['Все',...GROUPS.filter(g=>all.some(e=>e.group===g))];
  const list=all.filter(e=>(grp==='Все'||e.group===grp)&&e.name.toLowerCase().includes(q.toLowerCase()));
  V.innerHTML=starter()+`<button class="pri wide" id="nx" style="margin-bottom:10px">＋ Новое упражнение</button><input id="es" placeholder="Поиск" value="${esc(q)}" style="margin-bottom:8px"><div class="chips">${gs.map(g=>`<button data-g="${g}" class="${g===grp?'on':''}">${g}</button>`).join('')}</div>`+
  (list.length?`<div class="list">${list.map(e=>{const h=exHist(e.id)[0];return `<div class="row tap" data-e="${esc(e.id)}"><div class="grow"><b>${esc(e.name)}</b><small>${esc(e.group)}${h?' · последний раз '+nice(h.w.start):''}</small></div><span class="chev">›</span></div>`}).join('')}</div>`:`<p class="empty">${all.length?'Ничего не найдено.':'Упражнений пока нет. Нажмите «Новое упражнение».'}</p>`);
  const s=$('#seed');if(s)s.onclick=()=>tab('data');
  $('#nx').onclick=()=>exForm(null);
  const es=$('#es');es.oninput=()=>{q=es.value;const p=es.selectionStart;render();const n=$('#es');n.focus();n.setSelectionRange(p,p)};
  for(const b of $$('[data-g]',V))b.onclick=()=>{grp=b.dataset.g;render()};
  for(const r of $$('[data-e]',V))r.onclick=()=>go('ex1',r.dataset.e);
}
function exForm(e){
  ask(`<h3>${e?'Изменить упражнение':'Новое упражнение'}</h3><input id="mi" placeholder="Название, например «Жим лёжа»" value="${esc(e?e.name:'')}" maxlength="60"><select id="mg">${GROUPS.map(g=>`<option${g===(e?e.group:(grp==='Все'?'Ноги':grp))?' selected':''}>${g}</option>`).join('')}</select><label>Отдых между подходами, сек<input id="mr" inputmode="numeric" value="${e&&e.rest?e.rest:defRest}"></label><input id="mn" placeholder="Заметка: техника, настройка тренажёра" value="${esc(e&&e.note||'')}" maxlength="200">`,'Сохранить',()=>{
    const n=$('#mi').value.trim();if(!n){toast('Введите название');return false}
    put('ex',{...(e||{id:uid()}),name:n,group:$('#mg').value,rest:Math.max(0,Math.round(num($('#mr').value)))||defRest,note:$('#mn').value.trim()});needRender=true});
}
let ro=null;
function chart(svg,pts){if(ro){ro.disconnect();ro=null}
  const draw=()=>{const W=svg.clientWidth,H=svg.clientHeight;if(!W||!pts.length)return;const pl=46,pr=pts[0].b!=null?40:12,pt=14,pb=26,iw=W-pl-pr,ih=H-pt-pb;
    const am=Math.max(...pts.map(p=>p.a),1),bm=Math.max(...pts.map(p=>p.b||0),1),bw=iw/pts.length;let g='';
    for(let i=0;i<=4;i++){const y=pt+ih-ih*i/4;g+=`<line x1="${pl}" x2="${W-pr}" y1="${y}" y2="${y}" stroke="currentColor" opacity=".12"/><text x="${pl-6}" y="${y+4}" text-anchor="end" font-size="11" fill="currentColor" opacity=".6">${fmt(am*i/4)}</text>`+(pts[0].b!=null?`<text x="${W-pr+6}" y="${y+4}" font-size="11" fill="currentColor" opacity=".6">${Math.round(bm*i/4)}</text>`:'')}
    g+=pts.map((p,i)=>{const h=ih*p.a/am,bx=Math.min(bw*.7,48);return `<rect x="${pl+i*bw+(bw-bx)/2}" y="${pt+ih-h}" width="${Math.max(2,bx)}" height="${h}" rx="3" fill="#ff7a1a"><title>${esc(p.l)}: ${fmt(p.a)}</title></rect>`}).join('');
    if(pts[0].b!=null){const c=pts.map((p,i)=>[pl+i*bw+bw/2,pt+ih-ih*(p.b||0)/bm]);g+=`<polyline points="${c.map(x=>x.join(',')).join(' ')}" fill="none" stroke="currentColor" stroke-width="2.5"/>`+c.map(x=>`<circle cx="${x[0]}" cy="${x[1]}" r="3.5" fill="currentColor"/>`).join('')}
    const step=Math.ceil(pts.length/(W<520?4:7));g+=pts.map((p,i)=>i%step?'':`<text x="${pl+i*bw+bw/2}" y="${H-8}" text-anchor="middle" font-size="11" fill="currentColor" opacity=".6">${esc(p.s)}</text>`).join('');
    svg.innerHTML=g};
  ro=new ResizeObserver(draw);ro.observe(svg)}
function vEx1(V){
  const e=S.ex[cur];if(!e){tab('ex');return}
  $('#title').textContent=e.name;const H=exHist(e.id);
  let bk=null,bv=null,b1=0;for(const h of H)for(const s of h.sets){const k=num(s.kg),r=num(s.r);if(!bk||k>num(bk.kg))bk={...s,t:h.w.start};if(!bv||k*r>num(bv.kg)*num(bv.r))bv={...s,t:h.w.start};b1=Math.max(b1,r>0?k*(1+r/30):0)}
  V.innerHTML=`<p style="margin:0 4px 10px;color:var(--mut)">${esc(e.group)}${e.note?' · '+esc(e.note):''}</p>`+
  (H.length?`<div class="stats"><div><b>${esc(bk.kg)} кг</b><small>макс. вес · ${esc(bk.r)} повт</small></div><div><b>${fmt(num(bv.kg)*num(bv.r))}</b><small>лучший подход, кг</small></div><div><b>≈${Math.round(b1)} кг</b><small>разовый максимум</small></div></div><h2>Объём и максимальный вес по тренировкам</h2><div class="fig"><svg id="ch"></svg></div><div class="legend"><span><i style="background:#ff7a1a"></i>объём за тренировку, кг</span><span><i style="background:var(--ink)"></i>максимальный вес, кг</span></div><h2>История</h2>`+
  H.slice(0,40).map(h=>`<div class="list"><div class="row tap" data-w="${esc(h.w.id)}"><div class="grow"><b>${nice(h.w.start)}</b><small>${esc(h.w.name)}</small></div><b>${fmt(h.sets.reduce((t,s)=>t+Math.max(0,num(s.kg)*num(s.r)),0))} кг</b></div>${h.sets.map((s,j)=>`<div class="wl"><span>${j+1}. ${esc(s.r)} повт × ${esc(mn(s.kg))} кг${s.c?' <em class="pr">'+esc(s.c)+'</em>':''}${hrIn(s)}</span><span>= ${fmt(num(s.kg)*num(s.r))} кг</span></div>`).join('')}</div>`).join(''):`<p class="empty">Это упражнение ещё не выполнялось. Добавьте его в тренировку.</p>`)+
  `<div class="btns"><button id="xe">Изменить</button><button class="ghost" id="xd">Удалить</button></div>`;
  for(const r of $$('[data-w]',V))r.onclick=()=>go('wo',r.dataset.w);
  if(H.length)chart($('#ch'),H.slice(0,30).reverse().map(h=>({a:h.sets.reduce((t,s)=>t+Math.max(0,num(s.kg)*num(s.r)),0),b:Math.max(...h.sets.map(s=>num(s.kg))),l:nice(h.w.start),s:new Date(h.w.start).getDate()+'.'+pad(new Date(h.w.start).getMonth()+1)})));
  $('#xe').onclick=()=>exForm(e);
  $('#xd').onclick=()=>ask(`<p>Удалить упражнение «${esc(e.name)}»? Оно уберётся из шаблонов, а в прошлых тренировках останется под названием «Удалённое упражнение».</p>`,'Удалить',()=>{for(const r of Object.values(S.rt))if((r.items||[]).some(i=>i.ex===e.id))put('rt',{...r,items:r.items.filter(i=>i.ex!==e.id)});del('ex',e.id);setTimeout(()=>tab('ex'))});
}

/* ---------- Прогресс ---------- */
function vProg(V){
  $('#title').textContent='Прогресс';
  const F=finished(),now=Date.now(),wk=7*864e5;
  const mon=d=>{const x=new Date(d);x.setHours(0,0,0,0);x.setDate(x.getDate()-(x.getDay()+6)%7);return x.getTime()};
  const m0=mon(now),weeks=Array.from({length:12},(_,i)=>m0-(11-i)*wk);
  const pts=weeks.map(s=>{const ws=F.filter(w=>w.start>=s&&w.start<s+wk);const d=new Date(s);return {a:ws.reduce((t,w)=>t+vol(w),0),b:null,l:'неделя с '+d.getDate()+' '+MON[d.getMonth()],s:d.getDate()+'.'+pad(d.getMonth()+1)}});
  const w7=F.filter(w=>w.start>=m0),w30=F.filter(w=>w.start>now-30*864e5);
  let streak=0;for(let i=11;i>=0;i--){if(F.some(w=>w.start>=weeks[i]&&w.start<weeks[i]+wk))streak++;else if(i<11)break}
  const top=exList().map(e=>({e,h:exHist(e.id)})).filter(x=>x.h.length).sort((a,b)=>b.h.length-a.h.length);
  V.innerHTML=`<div class="stats"><div><b>${w7.length}</b><small>тренировок на этой неделе</small></div><div><b>${w30.length}</b><small>за 30 дней</small></div><div><b>${streak}</b><small>недель подряд</small></div></div>`+
  `<h2>Объём по неделям, кг</h2><div class="fig"><svg id="cw"></svg></div><div class="legend"><span><i style="background:#ff7a1a"></i>сумма «кг × повторы» за неделю</span></div>`+
  `<h2>Рекорды по упражнениям</h2>`+(top.length?`<div class="list">${top.map(({e,h})=>{let b=null;for(const x of h)for(const s of x.sets)if(!b||num(s.kg)>num(b.kg))b={...s,t:x.w.start};return `<div class="row tap" data-e="${esc(e.id)}"><div class="grow"><b>${esc(e.name)}</b><small>${h.length} трен. · рекорд ${nice(b.t)}</small></div><b style="white-space:nowrap">${esc(b.kg)} кг × ${esc(b.r)}</b></div>`}).join('')}</div>`:`<p class="empty">Рекорды появятся после первых тренировок.</p>`);
  chart($('#cw'),pts);
  for(const r of $$('[data-e]',V))r.onclick=()=>go('ex1',r.dataset.e);
}

/* ---------- Данные: файл копии ---------- */
const backupText=()=>JSON.stringify({v:2,ex:S.ex,rt:S.rt,wo:S.wo});
const stamp=()=>{const d=new Date();return ymd(d)+'-'+pad(d.getHours())+pad(d.getMinutes())};
function markBackup(){try{localStorage.setItem(LSB,Date.now())}catch(e){}render()}
async function saveFile(text,name,type){
  const blob=new Blob([text],{type});
  try{const f=new File([blob],name,{type});
    if(navigator.canShare&&navigator.canShare({files:[f]})){await navigator.share({files:[f],title:name});return 'shared'}}
  catch(e){if(e&&e.name==='AbortError')return 'cancel'}
  try{const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name;document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},4000);return 'download'}
  catch(e){}
  try{await navigator.clipboard.writeText(text);return 'copied'}catch(e){}
  return 'fail';
}
function restore(o){
  if(!o||typeof o!=='object'||!o.ex){toast('Это не похоже на копию дневника');return}
  const n=k=>Object.keys(o[k]||{}).length;
  ask(`<p>Добавить из копии ${n('ex')} упражнений, ${n('rt')} шаблонов и ${n('wo')} тренировок? Совпадающие записи заменятся, остальные останутся.</p>`,'Восстановить',()=>{
    for(const k of ['ex','rt','wo'])for(const x of Object.values(o[k]||{}))if(x&&x.id)S[k][x.id]=x;lsSave();toast('Восстановлено');needRender=true});
}
async function doBackup(){const r=await saveFile(backupText(),'дневник-тренировок-'+stamp()+'.json','application/json');
  if(r==='shared'||r==='download'){toast(r==='shared'?'Копия сохранена':'Файл скачан — он в «Загрузках»');markBackup()}else if(r==='copied'){toast('Файл не сохранился, копия скопирована текстом');markBackup()}else if(r==='fail'){tab('data');setTimeout(()=>{const t=$('#ij');if(t)t.value=backupText()});toast('Не получилось — текст копии в поле внизу')}}
function vData(V){
  $('#title').textContent='Данные';
  const rows=[['Дата','Начало','Тренировка','Упражнение','Группа','Подход','Кг','Повторы','Итог, кг','Комментарий','Пульс начало','Пульс середина','Пульс конец','Пульс макс']];
  const dec=v=>String(v).replace('.',',');
  for(const w of finished().slice().reverse())for(const it of w.items||[]){const e=S.ex[it.ex]||{};it.sets.forEach((s,j)=>rows.push([ymd(new Date(w.start)),hmOf(w.start),w.name,e.name||'',e.group||'',j+1,dec(s.kg),s.r,dec(num(s.kg)*num(s.r)),s.c||'',s.hr?s.hr.a:'',s.hr?s.hr.m:'',s.hr?s.hr.e:'',s.hr?s.hr.mx:'']))}
  const csv='﻿'+rows.map(r=>r.map(c=>/[";\n]/.test(String(c))?'"'+String(c).replace(/"/g,'""')+'"':c).join(';')).join('\n');
  const b=+localStorage.getItem(LSB)||0;
  V.innerHTML=`<div class="stats"><div><b>${Object.keys(S.ex).length}</b><small>упражнений</small></div><div><b>${Object.keys(S.rt).length}</b><small>шаблонов</small></div><div><b>${finished().length}</b><small>тренировок</small></div></div>`+
  `<h2>Копия в файл (например, в iCloud Drive)</h2><div class="list"><div class="row"><div class="grow"><b>Сохранить копию в файл</b><small>${b?'Последний раз: '+nice(b)+', '+hmOf(b):'Ещё ни разу'}. В окне «Поделиться» выберите «Сохранить в Файлы» → iCloud Drive.</small></div><button class="pri" id="fj">Сохранить</button></div>`+
  `<div class="row"><div class="grow"><b>Загрузить копию из файла</b><small>Файл копии этого или основного дневника.</small></div><button id="fo">Выбрать файл</button></div>`+
  `<div class="row"><div class="grow">Таблица всех подходов для Excel или Numbers</div><button id="fc">Сохранить</button></div></div><input type="file" id="ff" accept=".json,application/json,text/plain" hidden>`+
  `<h2>Через буфер обмена</h2><div class="list"><div class="row"><div class="grow">Скопировать полную копию текстом (её можно вставить в основной дневник: «Данные» → «Восстановить из копии»)</div><button id="cj">Копировать</button></div></div>`+
  `<textarea id="ij" placeholder="Или вставьте сюда текст полной копии из основного дневника"></textarea><p><button class="pri" id="ib">Восстановить из текста</button></p>`+
  `<h2>Настройки</h2><div class="list"><div class="row"><div class="grow">Цвет дневника</div><div class="skins"><button data-skin="lime" class="${document.documentElement.dataset.skin!=='blue'?'on':''}"><i style="background:#9fdc5c"></i>Салатовый</button><button data-skin="blue" class="${document.documentElement.dataset.skin==='blue'?'on':''}"><i style="background:#8ec3f2"></i>Голубой</button></div></div><div class="row"><div class="grow">Отдых между подходами по умолчанию, сек</div><input id="dr" inputmode="numeric" value="${defRest}" style="width:90px"></div>`+
  `<div class="row"><div class="grow">Пульс: <b class="z z1">зелёный</b> ниже</div><input id="hz1" inputmode="numeric" value="${HZ[0]}" style="width:90px"></div>`+
  `<div class="row"><div class="grow"><b class="z z2">жёлтый</b> ниже</div><input id="hz2" inputmode="numeric" value="${HZ[1]}" style="width:90px"></div>`+
  `<div class="row"><div class="grow"><b class="z z4">оранжевый</b> до, выше — <b class="z z3">красный</b></div><input id="hz3" inputmode="numeric" value="${HZ[2]}" style="width:90px"></div></div>`+
  `<p style="font-size:13px;color:var(--mut);margin:0 4px">Данные хранятся только в этом браузере на этом устройстве. Если удалить браузер или очистить его данные, они пропадут — поэтому время от времени сохраняйте копию в файл.</p><p style="font-size:13px;color:var(--mut);margin:8px 4px">Версия страницы: 4</p>`;
  const hz=()=>{const a=Math.round(num($('#hz1').value)),b=Math.round(num($('#hz2').value)),c=Math.round(num($('#hz3').value));if(!(a>30&&b>a&&c>=b&&c<250)){toast('Проверьте числа: каждое больше предыдущего');return}HZ=[a,b,c];try{localStorage.setItem('trener-hrz',JSON.stringify(HZ))}catch(e){}toast('Сохранено')};
  $('#hz1').onchange=hz;$('#hz2').onchange=hz;$('#hz3').onchange=hz;
  for(const b of $$('[data-skin]',V))b.onclick=()=>{const k=b.dataset.skin;if(k==='blue')document.documentElement.dataset.skin='blue';else document.documentElement.removeAttribute('data-skin');try{localStorage.setItem('trener-skin',k)}catch(e){}render()};
  $('#dr').onchange=()=>{defRest=Math.max(10,Math.round(num($('#dr').value)))||90;try{localStorage.setItem('trener-rest',defRest)}catch(e){}toast('Сохранено')};
  $('#fj').onclick=()=>doBackup();
  $('#fc').onclick=async()=>{const r=await saveFile(csv,'подходы-'+stamp()+'.csv','text/csv');if(r==='copied')toast('Таблица скопирована')};
  $('#fo').onclick=()=>$('#ff').click();
  $('#ff').onchange=async()=>{const f=$('#ff').files[0];$('#ff').value='';if(!f)return;try{restore(JSON.parse(await f.text()))}catch(e){toast('Не удалось прочитать файл')}};
  $('#cj').onclick=()=>navigator.clipboard.writeText(backupText()).then(()=>{toast('Скопировано');markBackup()}).catch(()=>{$('#ij').value=backupText();toast('Не скопировалось — текст в поле ниже')});
  $('#ib').onclick=()=>{let o;try{o=JSON.parse($('#ij').value)}catch(e){toast('Это не похоже на копию');return}restore(o)};
}

lsLoad();render();
try{navigator.storage&&navigator.storage.persist&&navigator.storage.persist()}catch(e){}
if('serviceWorker' in navigator&&location.protocol==='https:')navigator.serviceWorker.register('sw.js').catch(()=>{});
}
</script>
</body>
</html>
