# transport
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>WebForge – site visiteur et espace admin</title>
<meta name="claude:search" content="Site à deux pages : une page visiteur qui affiche le site publié sans code, et une page administrateur protégée par un code d’accès avec éditeur HTML, CSS et JavaScript, aperçu en direct et bouton Publier mon site. Ressemble à un mini CMS ou à un CodePen privé.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f5f4f0;--panel:#fff;--ink:#1f1f1c;--muted:#6b6a64;--line:#dcdad2;--accent:#c4552d;--accent-ink:#fff;--code-bg:#fbfaf7}
@media (prefers-color-scheme:dark){:root{--bg:#17171a;--panel:#212125;--ink:#ecebe6;--muted:#9a9990;--line:#34343a;--accent:#e8714a;--accent-ink:#17171a;--code-bg:#1b1b1f}}
*{box-sizing:border-box}
html,body{height:100%}
body{margin:0;background:var(--bg);color:var(--ink);font:15px/1.4 system-ui,-apple-system,"Segoe UI",sans-serif}
#app{height:100%;display:flex;flex-direction:column}
button{font:inherit;cursor:pointer;border:1px solid var(--line);background:var(--panel);color:var(--ink);padding:7px 12px;border-radius:7px}
button:hover{border-color:var(--accent)}
button.primary{background:var(--accent);color:var(--accent-ink);border-color:var(--accent);font-weight:600}
button:disabled{opacity:.55;cursor:default}
iframe{flex:1;width:100%;border:0;background:#fff;min-height:0}
.adminlink{position:fixed;right:10px;bottom:10px;font-size:12px;color:var(--muted);background:var(--panel);border:1px solid var(--line);border-radius:20px;padding:3px 10px;text-decoration:none;opacity:.6}
.adminlink:hover{opacity:1;color:var(--accent)}
.empty{margin:auto;text-align:center;padding:2rem;max-width:420px}
.empty h1{font-size:24px;margin:0 0 8px}.empty p{color:var(--muted);margin:0}
.login{margin:auto;width:min(360px,92vw);background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:24px}
.login h1{font-size:20px;margin:0 0 4px}.login p{color:var(--muted);margin:0 0 14px;font-size:14px}
input[type=text],input[type=password]{width:100%;font:inherit;padding:8px 10px;border-radius:7px;border:1px solid var(--line);background:var(--bg);color:var(--ink)}
.login input{margin-bottom:10px}
.login .row{display:flex;gap:8px}
.err{color:#d33;font-size:13px;min-height:18px;margin-top:8px}
header{display:flex;align-items:center;gap:8px;padding:10px 14px;border-bottom:1px solid var(--line);background:var(--panel);flex-wrap:wrap}
header h1{font-size:17px;margin:0;margin-right:auto}header h1 span{color:var(--accent)}
.badge{font-size:12px;padding:3px 9px;border-radius:20px;border:1px solid var(--line);color:var(--muted)}
.badge.ok{color:#2a8a4a;border-color:#2a8a4a}.badge.dirty{color:var(--accent);border-color:var(--accent)}
.admin main{flex:1;min-height:0;display:grid;grid-template-columns:1fr 1fr}
.pane{display:flex;flex-direction:column;min-width:0;min-height:0}
.pane+.pane{border-left:1px solid var(--line)}
.bar{display:flex;align-items:center;gap:6px;padding:7px 10px;border-bottom:1px solid var(--line);background:var(--panel)}
.tab{border:0;border-bottom:2px solid transparent;border-radius:0;background:none;padding:4px 10px;font-weight:600;color:var(--muted)}
.tab.active{color:var(--accent);border-bottom-color:var(--accent)}
textarea{flex:1;width:100%;resize:none;border:0;outline:0;padding:12px;background:var(--code-bg);color:var(--ink);font:13.5px/1.55 ui-monospace,"SF Mono",Menlo,Consolas,monospace;tab-size:2;white-space:pre;overflow:auto}
.msg{font-size:13px;color:var(--muted);padding:6px 14px;border-top:1px solid var(--line);background:var(--panel);min-height:30px}
#cfg{display:none;padding:12px 14px;border-bottom:1px solid var(--line);background:var(--panel);gap:10px;flex-wrap:wrap;align-items:end}
#cfg.open{display:flex}
#cfg label{font-size:12px;color:var(--muted);display:flex;flex-direction:column;gap:3px;flex:1;min-width:140px}
#cfg .chk{flex-direction:row;align-items:center;gap:6px;flex:none}
.mt{display:none}
@media (max-width:820px){
 .admin main{grid-template-columns:1fr}.pane+.pane{display:none;border-left:0}
 .admin.prev .pane:first-child{display:none}.admin.prev .pane+.pane{display:flex}.mt{display:inline-block}
}
</style>
</head>
<body>
<div id="app"></div>
<script type="application/json" id="pub">null</script>
<script>
(function(){
 var HASH='d403739344ea5b6ef310ce83205a40003a914b9edfda510b988940415ddf0fe4'; // SHA-256 du code admin
 var DKEY='wf:draft',SKEY='wf:auth',CKEY='wf:cfg',TKEY='wf:token';
 var app=document.getElementById('app');
 var published=null,draft=null,tab='html',timer=null;
 var starter={
  html:'<main>\n  <h1>Bienvenue !</h1>\n  <p>Ceci est mon site. Modifie-le depuis la page administrateur.</p>\n  <button id="btn">Clique-moi</button>\n  <p id="out"></p>\n</main>',
  css:'body{font-family:system-ui,sans-serif;background:#f0ece4;color:#222;display:grid;place-items:center;min-height:100vh;margin:0}\nmain{text-align:center;padding:2rem}\nbutton{padding:.6rem 1.2rem;border:0;border-radius:8px;background:#c4552d;color:#fff;font-size:1rem;cursor:pointer}',
  js:'var n=0;\ndocument.getElementById("btn").onclick=function(){\n  n++;\n  document.getElementById("out").textContent="Clics : "+n;\n};'
 };
 function clone(o){return JSON.parse(JSON.stringify(o))}
 function build(s){
  return '<!DOCTYPE html><html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><style>'+
   s.css.replace(/<\/style/gi,'<\\/style')+'</style></head><body>'+s.html+'<script>'+s.js.replace(/<\/script/gi,'<\\/script')+'<\/script></body></html>';
 }
 function same(a,b){return !!a&&!!b&&a.html===b.html&&a.css===b.css&&a.js===b.js}
 function store(k,v,s){try{(s?sessionStorage:localStorage).setItem(k,v)}catch(e){}}
 function read(k,s){try{return (s?sessionStorage:localStorage).getItem(k)}catch(e){return null}}
 function frame(s){var f=document.createElement('iframe');f.title='Site';f.setAttribute('sandbox','allow-scripts allow-modals allow-forms allow-popups');f.srcdoc=build(s);return f}
 function getCfg(){var c={};try{c=JSON.parse(read(CKEY)||'{}')}catch(e){}
  c.branch=c.branch||'main';c.token=read(TKEY,true)||read(TKEY)||'';return c}

 async function loadPublished(){
  try{var d=JSON.parse(document.getElementById('pub').textContent);
   if(d&&typeof d.html==='string')published={html:d.html,css:d.css||'',js:d.js||''}}catch(e){}
 }

 function route(){
  clearTimeout(timer);
  if(location.hash==='#admin')return read(SKEY,true)==='1'?adminView():loginView();
  visitorView();
 }

 function visitorView(){
  app.className='';app.innerHTML='';
  if(published)app.appendChild(frame(published));
  else app.innerHTML='<div class="empty"><h1>Site bientôt disponible</h1><p>Aucun contenu n’a encore été publié.</p></div>';
  var a=document.createElement('a');a.className='adminlink';a.href='#admin';a.textContent='Admin';app.appendChild(a);
 }

 function loginView(){
  app.className='';
  app.innerHTML='<div class="login"><h1>Espace administrateur</h1><p>Entre le code d’accès.</p>'+
   '<input id="pw" type="password" placeholder="Code d’accès" autocomplete="off" aria-label="Code d’accès">'+
   '<div class="row"><button class="primary" id="go">Entrer</button><button id="back">Retour au site</button></div><div class="err" id="err"></div></div>';
  var pw=document.getElementById('pw');pw.focus();
  async function tryLogin(){
   var err=document.getElementById('err');err.textContent='';
   try{
    var buf=await crypto.subtle.digest('SHA-256',new TextEncoder().encode(pw.value));
    var hex=Array.prototype.map.call(new Uint8Array(buf),function(b){return ('0'+b.toString(16)).slice(-2)}).join('');
    if(hex===HASH){store(SKEY,'1',true);adminView()}else{err.textContent='Code incorrect.';pw.select()}
   }catch(e){err.textContent='Vérification impossible (HTTPS requis).'}
  }
  document.getElementById('go').onclick=tryLogin;
  pw.onkeydown=function(e){if(e.key==='Enter')tryLogin()};
  document.getElementById('back').onclick=function(){location.hash=''};
 }

 function adminView(){
  if(!draft){var d=null;try{d=JSON.parse(read(DKEY)||'null')}catch(e){}draft=d||(published?clone(published):clone(starter))}
  var c=getCfg();
  app.className='admin';
  app.innerHTML='<header><h1>Web<span>Forge</span> · administration</h1><span class="badge" id="badge"></span>'+
   '<button class="mt" id="mt">Aperçu</button><button id="view">Voir le site</button><button id="out">Déconnexion</button>'+
   '<button class="primary" id="pubbtn">Publier mon site</button></header>'+
   '<main><section class="pane"><div class="bar"><button class="tab" data-t="html">HTML</button><button class="tab" data-t="css">CSS</button><button class="tab" data-t="js">JS</button></div>'+
   '<textarea id="code" spellcheck="false" autocapitalize="off" autocomplete="off" aria-label="Éditeur de code"></textarea></section>'+
   '<section class="pane"><div class="bar"><strong>Aperçu en direct</strong></div><div id="pv" style="flex:1;display:flex;min-height:0"></div></section></main>'+
   '<div class="msg" id="msg">Le brouillon est enregistré dans ce navigateur. « Publier mon site » le met en ligne sur la page d’accueil.</div>';
  var code=document.getElementById('code'),pv=document.getElementById('pv'),$=function(i){return document.getElementById(i)};
  function badge(){var b=$('badge'),ok=same(draft,published);b.textContent=!published?'Rien de publié':ok?'À jour ✓':'Modifications non publiées';b.className='badge '+(ok?'ok':'dirty')}
  function preview(){pv.innerHTML='';pv.appendChild(frame(draft))}
  function tabs(){document.querySelectorAll('.tab').forEach(function(t){t.classList.toggle('active',t.dataset.t===tab)});code.value=draft[tab]}
  tabs();preview();badge();
  document.querySelectorAll('.tab').forEach(function(t){t.onclick=function(){tab=t.dataset.t;tabs()}});
  code.oninput=function(){
   draft[tab]=code.value;badge();clearTimeout(timer);
   timer=setTimeout(function(){store(DKEY,JSON.stringify(draft));preview()},400);
  };
  code.onkeydown=function(e){if(e.key==='Tab'){e.preventDefault();var s=code.selectionStart;
   code.value=code.value.slice(0,s)+'  '+code.value.slice(code.selectionEnd);code.selectionStart=code.selectionEnd=s+2;code.oninput()}};
  $('mt').onclick=function(){var p=app.classList.toggle('prev');this.textContent=p?'Code':'Aperçu'};
  $('view').onclick=function(){location.hash=''};
  $('out').onclick=function(){try{sessionStorage.removeItem(SKEY)}catch(e){}location.hash=''};
  $('pubbtn').onclick=publish;
 }

 function b64(str){
  var bytes=new TextEncoder().encode(str),bin='';
  for(var i=0;i<bytes.length;i+=0x8000)bin+=String.fromCharCode.apply(null,bytes.subarray(i,i+0x8000));
  return btoa(bin);
 }
 async function publish(){
  var btn=document.getElementById('pubbtn'),msg=document.getElementById('msg');
  btn.disabled=true;msg.textContent='Publication en cours…';
  try{
   store(DKEY,JSON.stringify(draft));
   var art=window.claude&&claude.use?await claude.use('artifact'):null;
   if(!art){msg.textContent='Publication indisponible ici : ouvre la page depuis son lien publié, avec le compte propriétaire.';btn.disabled=false;return}
   var cl=document.documentElement.cloneNode(true);
   cl.removeAttribute('data-theme');
   cl.querySelector('#app').innerHTML='';cl.querySelector('#app').removeAttribute('class');
   var snap={html:draft.html,css:draft.css,js:draft.js};
   cl.querySelector('#pub').textContent=JSON.stringify(snap).replace(/</g,'\\u003c');
   await art.publish('<!DOCTYPE html>\n'+cl.outerHTML);
   msg.textContent='Site publié ✓ La page va se recharger.';
  }catch(e){
   var c=e&&e.code;
   msg.textContent=(c==='not_granted'||c==='not_writer')?'Seul le propriétaire de la page peut publier.':c==='conflict'?'Une autre version vient d’être publiée, la page se recharge.':'Échec de la publication.';
   btn.disabled=false;
  }
 }

 window.addEventListener('hashchange',route);
 loadPublished().then(route);
})();
</script>
</body>
</html>
