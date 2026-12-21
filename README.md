<!DOCTYPE html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>VYBE</title><meta name="theme-color" content="#2b2b2b">
<link rel="icon" id="fav"><link rel="apple-touch-icon" id="ati"><link rel="manifest" id="mf">
<style>
:root{--bg:#2b2b2b;--s1:#242424;--s2:#333;--s3:#3d3d3d;--fg:#e4e4e4;--mut:rgba(228,228,228,.6);--line:rgba(228,228,228,.1);--acc:#3d3d3d;--ease:cubic-bezier(.2,.8,.2,1)}
*{box-sizing:border-box;margin:0;-webkit-tap-highlight-color:transparent}
html,body{height:100%;background:var(--bg);color:var(--fg);font:15px/1.35 system-ui,sans-serif;overflow:hidden}
button,input{font:inherit;color:inherit;background:none;border:0;padding:0;cursor:pointer}button:focus{outline:0}button:focus-visible{outline:2px solid rgba(228,228,228,.45);outline-offset:2px}input{cursor:text;outline:0}
a{color:inherit;text-decoration:none}
.i{width:22px;height:22px;fill:currentColor;display:block;flex:none}
.ic,.play{display:grid;place-items:center;border-radius:50%;transition:transform .15s,background .2s,color .2s;color:var(--mut)}
.ic{width:40px;height:40px}.ic:hover,.ic.on{color:var(--fg)}.ic.on{color:var(--fg);background:var(--s3)}
.ic:active,.nav:active,.card:active{transform:scale(.93)}
.play{width:44px;height:44px;background:var(--fg);color:var(--bg)}.play:hover{filter:brightness(1.12)}
.play .i{width:24px;height:24px}
#splash{position:fixed;inset:0;background:var(--bg);display:grid;place-items:center;z-index:99;transition:opacity .6s}#splash.off{opacity:0;pointer-events:none}
.brand{display:flex;align-items:center;justify-content:center}.brand img{max-height:100%;max-width:100%;display:block}.logo-slot{display:block;min-width:28px;min-height:28px}
#app{display:grid;height:100%;grid-template-columns:240px 1fr;grid-template-rows:1fr auto}
#side{background:var(--s1);padding:24px 14px;display:flex;flex-direction:column;gap:6px;align-items:stretch}
#side .brand{margin:-24px -14px 14px;justify-content:flex-start}#side .brand img{width:100%;height:var(--bh,auto);max-height:none;object-fit:contain;object-position:left top}
.nav{display:flex;align-items:center;gap:14px;padding:11px 14px;border-radius:10px;color:var(--mut);transition:.2s;text-align:left}
.nav:hover,.nav.on{background:var(--s2);color:var(--fg)}
#main{overflow:auto;scroll-behavior:smooth}
.mhead{display:none}
.page{max-width:1100px;margin:0 auto;padding:36px 28px 40px;text-align:center;animation:in .45s var(--ease) both}
.page.s,.page.s *{animation:none!important}
h1{font-size:30px;margin-bottom:4px}h2{margin:34px 0 14px;font-size:19px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,168px));gap:16px;justify-content:center}
.card{display:block;background:var(--s1);border-radius:12px;padding:12px;transition:.25s var(--ease);animation:in .45s var(--ease) both}
.card:hover{background:var(--s3);transform:translateY(-4px)}
.cv{aspect-ratio:1;border-radius:8px;background:var(--s3) center/cover;margin-bottom:10px}.card.ar .cv{border-radius:50%}
.card b,.card small{display:block;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
small{color:var(--mut)}
.tiles{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,300px));gap:10px;justify-content:center}
.tile{display:flex;align-items:center;gap:12px;height:56px;background:var(--s2);border-radius:8px;overflow:hidden;text-align:left;padding:0 12px 0 0;transition:.2s;animation:in .4s var(--ease) both}.tile:hover,.tile.cur{background:var(--s3)}
.tile .cv{width:56px;height:56px;aspect-ratio:auto;margin:0;border-radius:0;flex:none}.tile b{min-width:0;font-weight:600;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.list{max-width:760px;margin:0 auto;text-align:left}
.row{display:grid;grid-template-columns:48px 1fr auto auto auto;gap:10px;align-items:center;padding:6px 8px;border-radius:10px;transition:background .2s;animation:in .35s var(--ease) both}
.row:hover,.row.cur{background:var(--s2)}.row .cv{width:48px;margin:0;border-radius:6px;padding:0}
.row b,.row small{display:block;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}.row .inf{min-width:0}
.hero{display:flex;flex-direction:column;align-items:center;gap:6px;margin-bottom:10px}.hero .cv{width:180px;margin:0 0 10px;box-shadow:0 14px 40px #0006}.hero .cv.r{border-radius:50%}
.pill{display:inline-block;background:var(--fg);color:var(--bg);padding:10px 26px;border-radius:24px;font-weight:600;margin:12px 4px 18px;transition:.15s}.pill:hover{transform:scale(1.04)}.pill.g{background:var(--s3);color:var(--fg)}
.sbox{display:flex;align-items:center;gap:12px;max-width:560px;margin:0 auto 22px;background:var(--s2);border-radius:28px;padding:0 20px;height:52px;color:var(--mut);transition:box-shadow .2s}
.sbox:focus-within{box-shadow:0 0 0 2px var(--fg);color:var(--fg)}.sbox input{flex:1;height:100%;font-size:16px}
.chips{display:flex;flex-wrap:wrap;gap:10px;justify-content:center}.chip{background:var(--s2);padding:10px 20px;border-radius:22px;transition:.2s}.chip:hover{background:var(--s3)}
.seg{display:flex;gap:6px;justify-content:center;flex-wrap:wrap;margin-bottom:22px}.seg button{display:flex;align-items:center;gap:8px;padding:9px 16px;border-radius:20px;background:var(--s2);color:var(--mut);transition:.2s}.seg button.on{background:var(--fg);color:var(--bg)}
.set{max-width:520px;margin:0 auto;display:flex;flex-direction:column;gap:10px}.set button{background:var(--s2);padding:14px;border-radius:10px;transition:.2s}.set button:hover{background:var(--s3)}
.empty{padding:50px 10px;color:var(--mut)}
@keyframes in{from{opacity:0;transform:translateY(10px)}}
/* barre de lecture : cachée tant que rien ne joue */
#bar{display:none;grid-column:1/3;background:var(--s1);border-top:1px solid var(--line);grid-template-columns:1fr minmax(300px,560px) 1fr;align-items:center;gap:16px;padding:10px 18px;height:84px}
body.has #bar{display:grid;animation:up .4s var(--ease)}@keyframes up{from{transform:translateY(100%)}}
.now{display:flex;gap:12px;align-items:center;min-width:0;text-align:left}.now .cv{width:56px;margin:0;flex:none;cursor:pointer}.now div{min-width:0}.now b,.now small{display:block;overflow:hidden;white-space:nowrap;text-overflow:ellipsis}
.mid{display:flex;flex-direction:column;align-items:center;gap:4px}.ctl{display:flex;align-items:center;justify-content:center;gap:10px}
.pr{display:flex;align-items:center;gap:10px;font-size:12px;color:var(--mut);width:100%}.pr span{width:36px;text-align:center;flex:none}
input[type=range]{-webkit-appearance:none;appearance:none;height:4px;border-radius:2px;flex:1;cursor:pointer;background:linear-gradient(90deg,var(--fg) var(--p,0%),var(--s3) var(--p,0%))}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:12px;height:12px;border-radius:50%;background:var(--fg)}
.vol{display:flex;justify-content:flex-end;align-items:center;gap:6px}.vol input{max-width:110px}
#tabs{display:none}
#full{position:fixed;inset:0;z-index:50;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:20px;padding:24px;text-align:center;background:var(--bg);overflow:hidden;transform:translateY(100%);transition:transform .5s var(--ease)}
#full.open{transform:none}#app{position:relative;z-index:1}.amb{position:fixed;inset:0;overflow:hidden;pointer-events:none}.amb i{position:absolute;inset:-20%;background:center/cover;filter:blur(70px) saturate(1.5);opacity:0;transition:opacity 1.4s}.amb i.on{opacity:.55}#amb{z-index:0;opacity:0;transition:opacity 1.2s;-webkit-mask-image:linear-gradient(#000 15%,transparent 85%);mask-image:linear-gradient(#000 15%,transparent 85%)}body.has[data-r=home] #amb{opacity:1}#full .amb{position:absolute;z-index:0}#full>*:not(.amb){position:relative;z-index:1}#full .big{width:min(76vw,370px);aspect-ratio:1;border-radius:14px;background:var(--s3) center/cover;box-shadow:0 20px 60px #0008;transition:transform .5s var(--ease)}
#full .pr{width:min(86vw,420px)}#full h3{font-size:22px}#full .ctl{gap:14px}#full .play{width:60px;height:60px}#full .play .i{width:30px;height:30px}
#sheet{position:fixed;inset:0;z-index:70;background:#0007;display:none;align-items:flex-end;justify-content:center}#sheet.on{display:flex}
#sheet div{background:var(--s1);width:min(440px,100%);border-radius:16px 16px 0 0;padding:18px;display:flex;flex-direction:column;gap:8px;animation:up .3s var(--ease)}#sheet button{background:var(--s2);padding:13px;border-radius:10px}#sheet .pill{background:var(--fg);color:var(--bg);font-weight:600}#sheet input[type=text]{background:var(--s2);padding:13px 14px;border-radius:10px;font-size:16px}.up{display:flex;align-items:center;gap:12px;background:var(--s2);padding:10px;border-radius:10px;cursor:pointer;color:var(--mut)}.up .cv{width:48px;margin:0;flex:none}
#toast{position:fixed;left:50%;bottom:110px;transform:translateX(-50%);background:var(--fg);color:var(--bg);padding:10px 18px;border-radius:20px;opacity:0;transition:.3s;z-index:99;pointer-events:none;text-align:center}#toast.on{opacity:1}
body.noanim *{animation:none!important;transition:none!important}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
@media(max-width:760px){
 #app{grid-template-columns:1fr;grid-template-rows:1fr}#side{display:none}
 .mhead{display:flex;justify-content:center;align-items:center;height:calc(56px + env(safe-area-inset-top));padding-top:env(safe-area-inset-top);background:var(--s1)}.mhead .brand{height:100%}.mhead .brand img{height:var(--mh,100%);width:auto}
 .page{padding:10px 14px calc(88px + env(safe-area-inset-bottom))}body.has .page{padding-bottom:calc(158px + env(safe-area-inset-bottom))}
 #bar{position:fixed;left:8px;right:8px;bottom:calc(62px + env(safe-area-inset-bottom));height:62px;padding:0 10px;border-radius:14px;border:0;background:var(--s2);grid-template-columns:1fr auto;gap:8px}
 #bar .mid .pr,#bar .vol,#bar .x{display:none}
 #tabs{display:flex;position:fixed;left:0;right:0;bottom:0;z-index:9;background:linear-gradient(rgba(36,36,36,0),rgba(36,36,36,.94) 35%);-webkit-backdrop-filter:blur(14px);backdrop-filter:blur(14px);padding-bottom:env(safe-area-inset-bottom)}
 #tabs .nav{flex:1;flex-direction:column;gap:4px;padding:10px 0 8px;font-size:11px;font-weight:500;border-radius:0;align-items:center;justify-content:center;background:none;color:var(--mut)}#tabs .nav.on{color:var(--fg)}#tabs .nav .i{width:24px;height:24px;transition:transform .25s var(--ease)}#tabs .nav.on .i{transform:scale(1.12)}
 .tiles{grid-template-columns:repeat(2,minmax(0,1fr))}.row{grid-template-columns:48px 1fr auto auto}.row .du{display:none}#toast{bottom:150px}h1{font-size:26px}}
</style></head><body>
<svg width="0" height="0" style="position:absolute"><symbol id="i-home" viewBox="0 0 24 24"><path d="M10 20v-6h4v6h5v-8h3L12 3 2 12h3v8z"/></symbol><symbol id="i-search" viewBox="0 0 24 24"><path d="M15.5 14h-.79l-.28-.27A6.47 6.47 0 0 0 16 9.5 6.5 6.5 0 1 0 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/></symbol><symbol id="i-lib" viewBox="0 0 24 24"><path d="M20 2H8c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h12c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2zm-2 5h-3v5.5a2.5 2.5 0 0 1-5 0 2.5 2.5 0 0 1 2.5-2.5c.57 0 1.08.19 1.5.51V5h4zM4 6H2v14c0 1.1.9 2 2 2h14v-2H4z"/></symbol><symbol id="i-play" viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></symbol><symbol id="i-pause" viewBox="0 0 24 24"><path d="M6 19h4V5H6zm8-14v14h4V5z"/></symbol><symbol id="i-prev" viewBox="0 0 24 24"><path d="M6 6h2v12H6zm3.5 6 8.5 6V6z"/></symbol><symbol id="i-next" viewBox="0 0 24 24"><path d="M6 18l8.5-6L6 6zM16 6v12h2V6z"/></symbol><symbol id="i-shuf" viewBox="0 0 24 24"><path d="M10.59 9.17 5.41 4 4 5.41l5.17 5.17zM14.5 4l2.04 2.04L4 18.59 5.41 20 17.96 7.46 20 9.5V4zm.33 9.41-1.41 1.41 3.13 3.13L14.5 20H20v-5.5l-2.04 2.04z"/></symbol><symbol id="i-rep" viewBox="0 0 24 24"><path d="M7 7h10v3l4-4-4-4v3H5v6h2zm10 10H7v-3l-4 4 4 4v-3h12v-6h-2z"/></symbol><symbol id="i-rep1" viewBox="0 0 24 24"><path d="M7 7h10v3l4-4-4-4v3H5v6h2zm10 10H7v-3l-4 4 4 4v-3h12v-6h-2zm-4-2V9h-1l-2 1v1h1.5v4z"/></symbol><symbol id="i-heart" viewBox="0 0 24 24"><path d="M16.5 3c-1.74 0-3.41.81-4.5 2.09C10.91 3.81 9.24 3 7.5 3 4.42 3 2 5.42 2 8.5c0 3.78 3.4 6.86 8.55 11.54L12 21.35l1.45-1.32C18.6 15.36 22 12.28 22 8.5 22 5.42 19.58 3 16.5 3zm-4.4 15.55-.1.1-.1-.1C7.14 14.24 4 11.39 4 8.5 4 6.5 5.5 5 7.5 5c1.54 0 3.04.99 3.57 2.36h1.87C13.46 5.99 14.96 5 16.5 5c2 0 3.5 1.5 3.5 3.5 0 2.89-3.14 5.74-7.9 10.05z"/></symbol><symbol id="i-heartf" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54z"/></symbol><symbol id="i-plus" viewBox="0 0 24 24"><path d="M19 13h-6v6h-2v-6H5v-2h6V5h2v6h6z"/></symbol><symbol id="i-vol" viewBox="0 0 24 24"><path d="M3 9v6h4l5 5V4L7 9zm13.5 3A4.5 4.5 0 0 0 14 7.97v8.05c1.48-.73 2.5-2.25 2.5-4.02z"/></symbol><symbol id="i-mute" viewBox="0 0 24 24"><path d="M16.5 12A4.5 4.5 0 0 0 14 7.97v2.21l2.45 2.45c.03-.2.05-.41.05-.63zm2.5 0c0 .94-.2 1.82-.54 2.64l1.51 1.51A8.8 8.8 0 0 0 21 12c0-4.28-2.99-7.86-7-8.77v2.06c2.89.86 5 3.54 5 6.71zM4.27 3 3 4.27 7.73 9H3v6h4l5 5v-6.73l4.25 4.25c-.67.52-1.42.93-2.25 1.18v2.06a8.99 8.99 0 0 0 3.69-1.81L19.73 21 21 19.73l-9-9zM12 4 9.91 6.09 12 8.18z"/></symbol><symbol id="i-down" viewBox="0 0 24 24"><path d="M7.41 8.59 12 13.17l4.59-4.58L18 10l-6 6-6-6z"/></symbol><symbol id="i-hist" viewBox="0 0 24 24"><path d="M13 3a9 9 0 0 0-9 9H1l3.89 3.89.07.14L9 12H6c0-3.87 3.13-7 7-7s7 3.13 7 7-3.13 7-7 7c-1.93 0-3.68-.79-4.94-2.06l-1.42 1.42A8.9 8.9 0 0 0 13 21a9 9 0 0 0 0-18zm-1 5v5l4.28 2.54.72-1.21-3.5-2.08V8z"/></symbol><symbol id="i-gear" viewBox="0 0 24 24"><path d="M19.14 12.94c.04-.3.06-.61.06-.94s-.02-.64-.07-.94l2.03-1.58a.49.49 0 0 0 .12-.61l-1.92-3.32a.49.49 0 0 0-.59-.22l-2.39.96c-.5-.38-1.03-.7-1.62-.94l-.36-2.54a.48.48 0 0 0-.48-.41h-3.84c-.24 0-.43.17-.47.41l-.36 2.54c-.59.24-1.13.57-1.62.94l-2.39-.96a.48.48 0 0 0-.59.22L2.74 8.87a.48.48 0 0 0 .12.61l2.03 1.58c-.05.3-.09.63-.09.94s.02.64.07.94l-2.03 1.58a.49.49 0 0 0-.12.61l1.92 3.32c.12.22.37.29.59.22l2.39-.96c.5.38 1.03.7 1.62.94l.36 2.54c.05.24.24.41.48.41h3.84c.24 0 .44-.17.47-.41l.36-2.54c.59-.24 1.13-.56 1.62-.94l2.39.96c.22.08.47 0 .59-.22l1.92-3.32c.12-.22.07-.47-.12-.61zM12 15.6A3.6 3.6 0 1 1 12 8.4a3.6 3.6 0 0 1 0 7.2z"/></symbol><symbol id="i-list" viewBox="0 0 24 24"><path d="M15 6H3v2h12zm0 4H3v2h12zM3 16h8v-2H3zM17 6v8.18A3 3 0 1 0 19 17V8h3V6z"/></symbol><symbol id="i-note" viewBox="0 0 24 24"><path d="M12 3v10.55A4 4 0 1 0 14 17V7h4V3z"/></symbol></svg>
<div id="splash"><div class="brand" data-logo="sq" style="height:150px"></div></div>
<div id="amb" class="amb"><i></i><i></i></div>
<div id="app">
 <aside id="side"><div class="brand" data-logo="bn"></div>
  <button class="nav" data-r="home"><svg class="i"><use href="#i-home"/></svg><span>Accueil</span></button>
  <button class="nav" data-r="search"><svg class="i"><use href="#i-search"/></svg><span>Recherche</span></button>
  <button class="nav" data-r="lib"><svg class="i"><use href="#i-lib"/></svg><span>Bibliothèque</span></button><button class="nav" data-r="set" style="margin-top:auto"><svg class="i"><use href="#i-gear"/></svg><span>Paramètres</span></button></aside>
 <main id="main"><div class="mhead"><div class="brand" data-logo="bn"></div></div><div id="view"></div></main>
 <footer id="bar">
  <div class="now"><div class="cv" id="bcv"></div><div><b id="bt"></b><small id="ba"></small></div></div>
  <div class="mid"><div class="ctl"><button class="ic x" id="shuf"><svg class="i"><use href="#i-shuf"/></svg></button><button class="ic" id="prev"><svg class="i"><use href="#i-prev"/></svg></button><button class="play" id="pp"><svg class="i"><use href="#i-play"/></svg></button><button class="ic" id="next"><svg class="i"><use href="#i-next"/></svg></button><button class="ic x" id="rep"><svg class="i"><use href="#i-rep"/></svg></button></div>
  <div class="pr"><span id="cur">0:00</span><input type="range" id="seek" min="0" max="1000" value="0"><span id="dur">0:00</span></div></div>
  <div class="vol"><button class="ic" id="mute"><svg class="i"><use href="#i-vol"/></svg></button><input type="range" id="vol" min="0" max="100" value="80" style="--p:80%"></div>
 </footer>
</div>
<nav id="tabs"><button class="nav" data-r="home"><svg class="i"><use href="#i-home"/></svg><span>Accueil</span></button><button class="nav" data-r="search"><svg class="i"><use href="#i-search"/></svg><span>Recherche</span></button><button class="nav" data-r="lib"><svg class="i"><use href="#i-lib"/></svg><span>Bibliothèque</span></button><button class="nav" data-r="set"><svg class="i"><use href="#i-gear"/></svg><span>Paramètres</span></button></nav>
<div id="full"><div class="amb"><i></i><i></i></div><button class="ic" id="close" style="position:absolute;top:calc(14px + env(safe-area-inset-top));left:14px"><svg class="i"><use href="#i-down"/></svg></button>
 <div class="big" id="fcv"></div><div><h3 id="ft"></h3><p style="color:var(--mut)" id="fa"></p></div>
 <div class="pr"><span id="fcur">0:00</span><input type="range" id="fseek" min="0" max="1000" value="0"><span id="fdur">0:00</span></div>
 <div class="ctl"><button class="ic" id="fshuf"><svg class="i"><use href="#i-shuf"/></svg></button><button class="ic" id="fprev"><svg class="i"><use href="#i-prev"/></svg></button><button class="play" id="fpp"><svg class="i"><use href="#i-play"/></svg></button><button class="ic" id="fnext"><svg class="i"><use href="#i-next"/></svg></button><button class="ic" id="frep"><svg class="i"><use href="#i-rep"/></svg></button></div></div>
<div id="sheet"><div id="shin"></div></div><div id="toast"></div>
<audio id="au" playsinline preload="metadata"></audio><input type="file" id="fd" webkitdirectory multiple hidden><input type="file" id="ff" multiple accept="audio/*,image/*" hidden><input type="file" id="pc" accept="image/*" hidden>
<script>
/* ============ CONFIG : logos (lien web ou nom de fichier placé à côté de index.html) ============ */
const LOGO_SQUARE = "https://i.postimg.cc/Ss7SBnnk/1.png";   // logo carré : favicon, icône d'installation, écran de démarrage
const LOGO_BANNER = "https://i.postimg.cc/fbYGJxWY/Vybe-logo.png";   // logo bannière : haut du menu (PC) et en-tête (mobile)
const BANNER = { desktopHeight: "auto", mobileHeight: "100%" };   // dimensions exactes de la bannière : à régler ici
/* ================================================================================================ */
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const ic=(n,c='i')=>`<svg class="${c}"><use href="#i-${n}"/></svg>`;
const seticon=(el,n)=>el.querySelector('use').setAttribute('href','#i-'+n);
const fmt=t=>isFinite(t)?Math.floor(t/60)+':'+String(Math.floor(t%60)).padStart(2,'0'):'0:00';
const bg=u=>u?`style="background-image:url('${esc(u)}')"`:'';
const norm=s=>String(s??'').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');
const sc=(f,q)=>{f=norm(f);return f.startsWith(q)?3:f.split(/[\s\-'’.,&]+/).some(w=>w.startsWith(q))?2:f.includes(q)?1:0};
let L={favs:[],pls:[],hist:[],noanim:false};try{L={...L,...JSON.parse(localStorage.getItem('vybe'))}}catch{}
const save=()=>{try{localStorage.setItem('vybe',JSON.stringify(L))}catch{}};
document.body.classList.toggle('noanim',L.noanim);
const S={artists:[],albums:[],tracks:[]};let dirH=null,pending=false;
const A=id=>S.artists.find(x=>x.id===id),B=id=>S.albums.find(x=>x.id===id),T=id=>S.tracks.find(x=>x.id===id);
$$('[data-logo]').forEach(el=>{const u=el.dataset.logo==='sq'?LOGO_SQUARE:LOGO_BANNER;el.innerHTML=u?`<img src="${esc(u)}" alt="VYBE">`:'<span class="logo-slot"></span>'});
if(LOGO_SQUARE){$('#fav').href=LOGO_SQUARE;$('#ati').href=LOGO_SQUARE}
document.documentElement.style.setProperty('--bh',BANNER.desktopHeight);document.documentElement.style.setProperty('--mh',BANNER.mobileHeight);
(()=>{const m={name:'VYBE',short_name:'VYBE',start_url:location.pathname,display:'standalone',background_color:'#2b2b2b',theme_color:'#2b2b2b',icons:LOGO_SQUARE?[{src:new URL(LOGO_SQUARE,location.href).href,sizes:'500x500',type:'image/png'}]:[]};
 $('#mf').href=URL.createObjectURL(new Blob([JSON.stringify(m)],{type:'application/manifest+json'}));
 if('serviceWorker'in navigator&&location.protocol.startsWith('http'))navigator.serviceWorker.register('sw.js').catch(()=>{})})();
setTimeout(()=>$('#splash').classList.add('off'),900);

/* ---- Lecteur ---- */
const au=$('#au');au.volume=.8;let queue=[],qi=-1,shuf=false,rep=0,seeking=false;
const cur=()=>T(queue[qi]);
function play(ids,i){queue=ids;qi=i;load()}
function load(){const t=cur();if(!t)return;if(t.file){if(au._u)URL.revokeObjectURL(au._u);au._u=URL.createObjectURL(t.file);au.src=au._u}else au.src=t.audioUrl||'';au.play().catch(()=>{});
 L.hist=[t.id,...L.hist.filter(x=>x!==t.id)].slice(0,50);save();document.body.classList.add('has');ui();ambient(t.coverUrl);media(t);render(1)}
function nxt(auto){if(!queue.length)return;if(auto&&rep===2){au.currentTime=0;au.play();return}
 if(shuf&&queue.length>1){let n;do n=Math.random()*queue.length|0;while(n===qi);qi=n}else if(qi<queue.length-1)qi++;else if(rep===1||!auto)qi=0;else{au.pause();ambient('');return}load()}
function prv(){if(au.currentTime>3){au.currentTime=0;return}qi=qi>0?qi-1:queue.length-1;load()}
const toggle=()=>au.paused?au.play().catch(()=>{}):au.pause();
function ui(){const t=cur()||{};$('#bt').textContent=$('#ft').textContent=t.title||'';$('#ba').textContent=$('#fa').textContent=t.artistName||'';
 $('#bcv').style.backgroundImage=$('#fcv').style.backgroundImage=t.coverUrl?`url('${t.coverUrl}')`:'';$('#full').style.setProperty('--acc',t.accentColor||'#3d3d3d');
 ['#shuf','#fshuf'].forEach(s=>$(s).classList.toggle('on',shuf));
 ['#rep','#frep'].forEach(s=>{$(s).classList.toggle('on',rep>0);seticon($(s),rep===2?'rep1':'rep')})}
function media(t){if(!('mediaSession'in navigator))return;navigator.mediaSession.metadata=new MediaMetadata({title:t.title,artist:t.artistName,album:t.albumTitle,artwork:t.coverUrl?[{src:t.coverUrl,sizes:'512x512'}]:[]});
 [['play',()=>au.play()],['pause',()=>au.pause()],['nexttrack',()=>nxt()],['previoustrack',prv],['seekto',e=>{au.currentTime=e.seekTime}]].forEach(([a,f])=>{try{navigator.mediaSession.setActionHandler(a,f)}catch{}})}
function pstate(){const p=au.paused;['#pp','#fpp'].forEach(s=>seticon($(s),p?'play':'pause'));$('#full').classList.toggle('paused',p);if('mediaSession'in navigator)navigator.mediaSession.playbackState=p?'paused':'playing'}
au.onplay=au.onpause=pstate;
au.ontimeupdate=()=>{const d=au.duration||0,v=d?au.currentTime/d*1000:0;if(!seeking)['#seek','#fseek'].forEach(s=>{$(s).value=v;$(s).style.setProperty('--p',v/10+'%')});
 $('#cur').textContent=$('#fcur').textContent=fmt(au.currentTime);$('#dur').textContent=$('#fdur').textContent=fmt(d);
 if(d&&'mediaSession'in navigator)try{navigator.mediaSession.setPositionState({duration:d,position:au.currentTime})}catch{}};
au.onloadedmetadata=()=>{const t=cur();if(t&&!t.duration&&isFinite(au.duration))t.duration=au.duration};au.onended=()=>nxt(true);au.onerror=()=>toast('Lecture impossible : lien expiré ou bloqué (CORS).');
['#seek','#fseek'].forEach(s=>{const e=$(s);e.oninput=()=>{seeking=true;e.style.setProperty('--p',e.value/10+'%')};e.onchange=()=>{if(au.duration)au.currentTime=e.value/1000*au.duration;seeking=false}});
$('#vol').oninput=e=>{au.volume=e.target.value/100;au.muted=false;e.target.style.setProperty('--p',e.target.value+'%');seticon($('#mute'),au.volume?'vol':'mute')};
$('#mute').onclick=()=>{au.muted=!au.muted;seticon($('#mute'),au.muted?'mute':'vol')};
[['#pp','#fpp',toggle],['#next','#fnext',()=>nxt()],['#prev','#fprev',prv],['#shuf','#fshuf',()=>{shuf=!shuf;ui()}],['#rep','#frep',()=>{rep=(rep+1)%3;ui()}]].forEach(([a,b,f])=>{$(a).onclick=f;$(b).onclick=f});
$('.now').onclick=()=>{if(cur())$('#full').classList.add('open')};$('#close').onclick=()=>$('#full').classList.remove('open');
let ai=0;function ambient(u){ai^=1;$$('.amb').forEach(b=>{const[a,c]=b.children,on=ai?a:c,off=ai?c:a;off.classList.remove('on');if(u){on.style.backgroundImage=`url("${u}")`;on.classList.add('on')}else on.classList.remove('on')})}
const typing=e=>e.target.matches&&e.target.matches('input[type=search],input[type=text],textarea');
addEventListener('keydown',e=>{if(e.code==='Space'&&!typing(e)){e.preventDefault();if(cur()&&!e.repeat)toggle()}});
addEventListener('keyup',e=>{if(e.code==='Space'&&!typing(e))e.preventDefault()});
function toast(m){const t=$('#toast');t.textContent=m;t.classList.add('on');clearTimeout(toast.h);toast.h=setTimeout(()=>t.classList.remove('on'),3000)}

/* ---- Vues ---- */
let CTX=[],sq='',tab='fav';const reg=ids=>CTX.push(ids.filter(T))-1;
const rows=(ids,k=reg(ids))=>CTX[k].map(T).map((t,i)=>`<div class="row ${cur()?.id===t.id?'cur':''}" style="animation-delay:${Math.min(i,14)*25}ms"><button class="cv" ${bg(t.coverUrl)} data-p="${k}:${i}"></button><div class="inf"><b>${esc(t.title)}</b><small>${esc(t.artistName)} · ${esc(t.albumTitle||'')}</small></div><small class="du">${t.duration?fmt(t.duration):''}</small><button class="ic ${L.favs.includes(t.id)?'on':''}" data-f="${t.id}">${ic(L.favs.includes(t.id)?'heartf':'heart')}</button><button class="ic" data-a="${t.id}">${ic('plus')}</button></div>`).join('')||'<div class="empty">Rien ici pour le moment.</div>';
const list=ids=>`<div class="list">${rows(ids)}</div>`;
const cards=(arr,k,cls='')=>`<div class="grid">${arr.map((x,i)=>`<a class="card ${cls}" href="#/${k}/${esc(x.id)}" style="animation-delay:${i*35}ms"><div class="cv" ${bg(x.coverUrl||x.avatarUrl)}></div><b>${esc(x.title||x.name)}</b><small>${esc(x.artistName||(A(x.artistId)?.name)||x.year||'')}</small></a>`).join('')}</div>`;
const PLC={},allPl=()=>L.pls.map(p=>({...p,coverUrl:PLC[p.id]||''}));
const pill=(k,x='')=>`<button class="pill" data-all="${k}">Lire</button>${x}`;
const P={
home(){if(!S.tracks.length)return`<div class="empty">${libMsg()}</div>`;
 const h=new Date().getHours(),hs=L.hist.filter(T).slice(0,6),k=reg(hs);
 return`<h1>${h<5||h>=18?'Bonsoir':'Bonjour'}</h1>`+(hs.length?`<h2>Reprendre</h2><div class="tiles">${hs.map((id,i)=>`<button class="tile ${cur()?.id===id?'cur':''}" data-p="${k}:${i}" style="animation-delay:${i*40}ms"><div class="cv" ${bg(T(id).coverUrl)}></div><b>${esc(T(id).title)}</b></button>`).join('')}</div>`:'')
 +(S.artists.length?`<h2>Artistes</h2>${cards(S.artists,'artist','ar')}`:'')+(S.albums.length?`<h2>Albums</h2>${cards(S.albums,'album')}`:'')
 +`<h2>Récemment ajoutés</h2>${list(S.tracks.slice().sort((a,b)=>(b.createdAt?.seconds||0)-(a.createdAt?.seconds||0)).slice(0,12).map(t=>t.id))}`},
search(){return`<div class="sbox">${ic('search')}<input id="q" type="search" placeholder="Titres, artistes, albums…" value="${esc(sq)}" autocomplete="off"></div><div id="sres">${sres()}</div>`},
artist(id){const a=A(id);if(!a)return'<div class="empty">Artiste introuvable.</div>';const ids=S.tracks.filter(t=>t.artistId===id).map(t=>t.id);
 return`<div class="hero"><div class="cv r" ${bg(a.avatarUrl)}></div><small>ARTISTE</small><h1>${esc(a.name)}</h1><p style="color:var(--mut);max-width:520px">${esc(a.bio)}</p>${pill(reg(ids))}</div>${list(ids)}<h2>Albums</h2>${cards(S.albums.filter(x=>x.artistId===id),'album')}`},
album(id){const a=B(id);if(!a)return'<div class="empty">Album introuvable.</div>';const ids=S.tracks.filter(t=>t.albumId===id).map(t=>t.id);
 return`<div class="hero"><div class="cv" ${bg(a.coverUrl)}></div><small>ALBUM · ${esc(a.category||'')}</small><h1>${esc(a.title)}</h1><p style="color:var(--mut)">${esc(A(a.artistId)?.name||'')} · ${esc(a.year||'')}</p>${pill(reg(ids))}</div>${list(ids)}`},
pl(id){const p=allPl().find(x=>x.id===id);if(!p)return'<div class="empty">Playlist introuvable.</div>';const ids=(p.trackIds||[]).filter(T);
 return`<div class="hero"><div class="cv" ${bg(p.coverUrl)}></div><small>PLAYLIST</small><h1>${esc(p.name)}</h1>${pill(reg(ids),`<button class="pill g" data-cov="${esc(p.id)}">Changer la cover</button><button class="pill g" data-del="${esc(p.id)}">Supprimer</button>`)}</div>${list(ids)}`},
set(){return`<h1>Paramètres</h1><div style="height:18px"></div><div class="set"><button data-pick>Choisir le dossier de musique</button>${dirH?'<button data-reconn>Réanalyser le dossier</button>':''}<button data-files>Choisir des fichiers (secours)</button><button data-anim>Animations : ${L.noanim?'désactivées':'activées'}</button><button data-clr="hist">Effacer l’historique</button><button data-clr="favs">Supprimer les favoris</button><button data-clr="pls">Supprimer mes playlists</button></div>`},
lib(){const tb=[['fav','heartf','Titres likés ('+L.favs.filter(T).length+')'],['hist','hist','Historique'],['pl','list','Playlists ('+L.pls.length+')']];
 let b='';if(tab==='fav')b=list(L.favs);else if(tab==='hist')b=(L.hist.length?`<button class="pill g" data-clr="hist">Effacer l’historique</button>`:'')+list(L.hist);
 else if(tab==='pl')b=`<button class="pill" data-np="">Nouvelle playlist</button>${allPl().length?cards(allPl(),'pl'):'<div class="empty">Aucune playlist.</div>'}`;

 return`<h1>Bibliothèque</h1><div class="seg" style="margin-top:16px">${tb.map(([k,i,n])=>`<button class="${tab===k?'on':''}" data-t="${k}">${ic(i)}${n}</button>`).join('')}</div>${b}`}};
function sres(){const q=norm(sq.trim());if(!q){const c=[...new Set(S.tracks.map(t=>t.category).filter(Boolean))];return c.length?`<h2>Parcourir</h2><div class="chips">${c.map(x=>`<button class="chip" data-q="${esc(x)}">${esc(x)}</button>`).join('')}</div>`:'<div class="empty">Tape pour rechercher.</div>'}
 const best=(it,fs)=>Math.max(...fs.map(([v,w])=>sc(v,q)*w));
 const f=(arr,fs)=>arr.map(x=>[x,best(x,fs(x))]).filter(x=>x[1]>0).sort((a,b)=>b[1]-a[1]).map(x=>x[0]);
 const ar=f(S.artists,x=>[[x.name,1]]),al=f(S.albums,x=>[[x.title,1],[x.artistId&&A(x.artistId)?.name,.8]]),tr=f(S.tracks,x=>[[x.title,1.1],[x.artistName,1],[x.albumTitle,.9],[x.category,.5]]).slice(0,30).map(t=>t.id);
 return(ar.length?`<h2>Artistes</h2>${cards(ar,'artist','ar')}`:'')+(al.length?`<h2>Albums</h2>${cards(al,'album')}`:'')+(tr.length?`<h2>Titres</h2>${list(tr)}`:'')||'<div class="empty">Aucun résultat.</div>'}
function render(soft){const [r,id]=(location.hash.slice(2)||'home').split('/');CTX=[];document.body.dataset.r=r;
 const on=r==='artist'||r==='album'?'home':r==='pl'?'lib':r;$$('[data-r]').forEach(b=>b.classList.toggle('on',b.dataset.r===on));
 const y=$('#main').scrollTop;$('#view').innerHTML=`<div class="page ${soft?'s':''}">${(P[r]||P.home)(id)}</div>`;
 if(r==='search'){const q=$('#q');q.oninput=e=>{sq=e.target.value;CTX=[];$('#sres').innerHTML=sres()};if(!soft&&innerWidth>760)q.focus()}
 if(soft)$('#main').scrollTop=y}
function sheet(tid){const h=L.pls.map(p=>`<button data-ap="${p.id}|${tid}">${esc(p.name)}</button>`).join('');$('#shin').innerHTML=h+`<button data-np="${tid}">Nouvelle playlist</button>`;$('#sheet').classList.add('on')}
document.addEventListener('click',e=>{if(e.target.id==='sheet')return $('#sheet').classList.remove('on');const t=e.target.closest('button');if(!t)return;const d=t.dataset;
 if(d.p){const[k,i]=d.p.split(':');if(cur()&&cur().id===CTX[k][+i])toggle();else play(CTX[k],+i)}
 else if(d.f){const i=L.favs.indexOf(d.f);i<0?L.favs.push(d.f):L.favs.splice(i,1);save();render(1)}
 else if(d.a)sheet(d.a)
 else if(d.ap){const[p,tid]=d.ap.split('|'),o=L.pls.find(x=>x.id===p);if(o&&!o.trackIds.includes(tid)){o.trackIds.push(tid);save()}$('#sheet').classList.remove('on');toast('Ajouté à « '+o.name+' »')}
 else if(d.np!==undefined)newPl(d.np)
 else if(d.mk!==undefined)mkPl(d.mk)
 else if(d.cov){covFor=d.cov;$('#pc').click()}
 else if(d.all!==undefined){if(CTX[d.all].length)play(CTX[d.all],0)}
 else if(d.del){L.pls=L.pls.filter(p=>p.id!==d.del);kv('plc:'+d.del,null).catch(()=>{});delete PLC[d.del];save();tab='pl';location.hash='#/lib'}
 else if(d.t){tab=d.t;render()}
 else if(d.q){sq=d.q;render()}
 else if(d.clr){if(confirm('Confirmer ?')){if(d.clr==='pls')L.pls.forEach(p=>{kv('plc:'+p.id,null).catch(()=>{});delete PLC[p.id]});L[d.clr]=[];save();render(1)}}
 else if('anim'in d){L.noanim=!L.noanim;document.body.classList.toggle('noanim',L.noanim);save();render(1)}
 else if('pick'in d)pick()
 else if('reconn'in d)openLib()
 else if('files'in d)$('#ff').click()
 else if(d.r){location.hash==='#/'+d.r?render():location.hash='#/'+d.r}});
/* ---- Bibliothèque locale : dossier Artiste/Album/titres ---- */
const AUD=/\.(mp3|m4a|aac|flac|ogg|opus|wav)$/i,IMG=/\.(jpe?g|png|webp)$/i,slug=s=>norm(s).replace(/[^a-z0-9]+/g,'-').replace(/^-|-$/g,'')||'x';
const libMsg=()=>`<p style="margin-bottom:8px">${pending?'Autorise à nouveau l’accès à ton dossier de musique.':'Choisis le dossier qui contient ta musique.'}</p>`+(pending?'<button class="pill" data-reconn>Reconnecter ma musique</button>':'<button class="pill" data-pick>Choisir mon dossier de musique</button>');
const kv=(k,v)=>new Promise((ok,ko)=>{const r=indexedDB.open('vybe',1);r.onupgradeneeded=()=>r.result.createObjectStore('k');r.onerror=ko;r.onsuccess=()=>{const s=r.result.transaction('k',v===undefined?'readonly':'readwrite').objectStore('k'),q=v===undefined?s.get(k):s.put(v,k);q.onsuccess=()=>ok(q.result);q.onerror=ko}});
async function tags(f){const o={};try{
 const h=new Uint8Array(await f.slice(0,10).arrayBuffer());if(h[0]!==73||h[1]!==68||h[2]!==51||h[3]<3)return o;
 const v=h[3],d=new Uint8Array(await f.slice(10,10+((h[6]<<21)|(h[7]<<14)|(h[8]<<7)|h[9])).arrayBuffer());
 const td=(b,e)=>{if(e===1)return new TextDecoder(b[0]===254&&b[1]===255?'utf-16be':'utf-16le').decode(b.slice(b[0]>=254&&b[1]>=254?2:0));return new TextDecoder(e===2?'utf-16be':e===3?'utf-8':'iso-8859-1').decode(b)};
 for(let p=0;p+10<=d.length;){const id=String.fromCharCode(...d.slice(p,p+4));if(!/^[A-Z0-9]{4}$/.test(id))break;
  const z=v===4?((d[p+4]<<21)|(d[p+5]<<14)|(d[p+6]<<7)|d[p+7]):((d[p+4]<<24)|(d[p+5]<<16)|(d[p+6]<<8)|d[p+7]),b=d.slice(p+10,p+10+z);p+=10+z;
  if(id[0]==='T'&&id!=='TXXX')o[id]=td(b.slice(1),b[0]).replace(/\0[\s\S]*$/,'').trim();
  else if(id==='APIC'&&!o.pic&&z>20){let i=1;while(i<b.length&&b[i]!==0)i++;const mime=td(b.slice(1,i),0);i+=2;
   if(b[0]===1||b[0]===2){while(i<b.length-1&&!(b[i]===0&&b[i+1]===0))i+=2;i+=2}else{while(i<b.length&&b[i]!==0)i++;i++}
   o.pic=new Blob([b.slice(i)],{type:/^image\//.test(mime)?mime:'image/jpeg'})}}}catch{}return o}
async function build(files){
 const good=n=>/^(cover|folder|front|album|artist|avatar|icon|icn|photo|logo)/.test(norm(n)),cov={},U=f=>f?URL.createObjectURL(f):'';
 files.forEach(x=>{let r=x.parts.slice(1);if(r.length>2&&/^(artistes?|artists?)$/.test(norm(r[0])))r=r.slice(1);x.rel=r});
 files.filter(x=>IMG.test(x.f.name)).forEach(x=>{const k=x.rel.slice(0,-1).join('/');if(!cov[k]||(good(x.f.name)&&!good(cov[k].name)))cov[k]=x.f});
 const list=files.filter(x=>AUD.test(x.f.name)),ar={},al={},tr=[];let n=0;
 for(const x of list){if(++n%40===0){toast('Analyse… '+n+' / '+list.length);await new Promise(r=>setTimeout(r))}
  const d=x.rel.slice(0,-1),g=await tags(x.f),base=x.f.name.replace(/\.[^.]+$/,''),m=base.match(/^(\d+)[\s.\-_]+(.+)$/);
  const artist=d[0]||g.TPE2||g.TPE1||'Artiste inconnu',album=d[1]||g.TALB||'Singles',aid=slug(artist),lid=aid+'-'+slug(album);
  const cat=(g.TCON||'').replace(/^\(\d+\)/,'').trim(),ls=Math.round(x.f.lastModified/1000),tc=d.length>2?cov[d.join('/')]:null;
  if(!ar[aid])ar[aid]={id:aid,name:artist,bio:'',avatarUrl:U(d[0]&&cov[d[0]]),createdAt:{seconds:ls}};
  if(!al[lid])al[lid]={id:lid,title:album,artistId:aid,year:parseInt(g.TDRC||g.TYER)||'',category:cat,coverUrl:U(d.length>1&&cov[d.slice(0,2).join('/')])};
  if(!al[lid].coverUrl&&g.pic)al[lid].coverUrl=U(g.pic);
  tr.push({id:slug(x.rel.join('/')),title:g.TIT2||(m?m[2]:base),artistId:aid,artistName:artist,albumId:lid,albumTitle:album,category:cat,file:x.f,own:U(tc),no:parseInt(g.TRCK)||(m?+m[1]:(/^\d+/.test(d[2]||'')?parseInt(d[2]):999)),createdAt:{seconds:ls}})}
 tr.sort((a,b)=>a.albumId.localeCompare(b.albumId)||a.no-b.no||a.title.localeCompare(b.title));
 Object.values(al).forEach(a=>{if(!a.coverUrl)a.coverUrl=tr.find(t=>t.albumId===a.id&&t.own)?.own||''});
 tr.forEach(t=>t.coverUrl=t.own||al[t.albumId].coverUrl);
 S.albums=Object.values(al).sort((a,b)=>a.title.localeCompare(b.title));
 S.artists=Object.values(ar).sort((a,b)=>a.name.localeCompare(b.name)).map(a=>({...a,avatarUrl:a.avatarUrl||S.albums.find(x=>x.artistId===a.id&&x.coverUrl)?.coverUrl||''}));
 S.tracks=tr;pending=false;render();toast(tr.length+' titres · '+S.albums.length+' albums')}
async function walk(h,parts,out){for await(const e of h.values()){if(e.kind==='directory')await walk(e,[...parts,e.name],out);else if(AUD.test(e.name)||IMG.test(e.name))out.push({f:await e.getFile(),parts:[...parts,e.name]})}}
async function scanH(h){dirH=h;toast('Lecture du dossier…');const out=[];await walk(h,[h.name],out);await build(out)}
async function openLib(){try{if(dirH){let p=await dirH.queryPermission({mode:'read'});if(p!=='granted')p=await dirH.requestPermission({mode:'read'});if(p==='granted')return scanH(dirH)}}catch{}pick()}
async function pick(){if('showDirectoryPicker'in window){try{const h=await showDirectoryPicker({mode:'read'});kv('dir',h).catch(()=>{});await scanH(h)}catch(e){if(e.name!=='AbortError')toast('Dossier impossible à ouvrir : '+e.message)}}else $('#fd').click()}
$('#fd').onchange=e=>build([...e.target.files].filter(f=>AUD.test(f.name)||IMG.test(f.name)).map(f=>({f,parts:(f.webkitRelativePath||'Musique/'+f.name).split('/')})));
$('#ff').onchange=e=>build([...e.target.files].map(f=>({f,parts:['Musique',f.name]})));
if('showDirectoryPicker'in window)kv('dir').then(async hd=>{if(!hd)return;dirH=hd;try{if(await hd.queryPermission({mode:'read'})==='granted')scanH(hd);else{pending=true;render(1)}}catch{}}).catch(()=>{});
let pend=null,covFor=null;
const shrink=(f,max=512)=>new Promise(ok=>{const i=new Image(),u=URL.createObjectURL(f);i.onload=()=>{const k=Math.min(1,max/Math.max(i.width,i.height)),c=document.createElement('canvas');c.width=Math.round(i.width*k);c.height=Math.round(i.height*k);c.getContext('2d').drawImage(i,0,0,c.width,c.height);URL.revokeObjectURL(u);c.toBlob(ok,'image/jpeg',.88)};i.src=u});
function newPl(tid){pend=null;covFor=null;$('#shin').innerHTML=`<b style="text-align:center;margin-bottom:4px">Nouvelle playlist</b><input id="pn" type="text" placeholder="Nom de la playlist" maxlength="60" autocomplete="off"><label class="up" for="pc"><span id="pcp" class="cv"></span><span>Choisir une cover (facultatif)</span></label><button class="pill" data-mk="${tid||''}">Créer</button>`;$('#sheet').classList.add('on');if(innerWidth>760)$('#pn').focus()}
async function mkPl(tid){const n=$('#pn').value.trim();if(!n){toast('Donne un nom à la playlist.');return}
 const o={id:'l'+Date.now(),name:n,trackIds:tid?[tid]:[]};L.pls.push(o);save();
 if(pend){PLC[o.id]=URL.createObjectURL(pend);try{await kv('plc:'+o.id,pend)}catch{toast('Cover non enregistrée.')}}
 pend=null;$('#sheet').classList.remove('on');toast('Playlist « '+n+' » créée');render(1)}
$('#pc').onchange=async e=>{const f=e.target.files[0];e.target.value='';if(!f)return;const b=await shrink(f);
 if(covFor){const id=covFor;covFor=null;PLC[id]=URL.createObjectURL(b);try{await kv('plc:'+id,b)}catch{toast('Cover non enregistrée.')}render(1)}
 else{pend=b;const p=$('#pcp');if(p)p.style.backgroundImage=`url("${URL.createObjectURL(b)}")`}};
L.pls.forEach(p=>kv('plc:'+p.id).then(b=>{if(b){PLC[p.id]=URL.createObjectURL(b);render(1)}}).catch(()=>{}));
window.onhashchange=()=>{render();$('#main').scrollTop=0};render();
</script></body></html>
