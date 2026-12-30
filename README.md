<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Simulateur de lampes à décharge</title>
<meta name="claude:search" content="Simulateur interactif du démarrage de lampes à décharge : sodium haute et basse pression (SOX), iodures métalliques céramique et quartz, ballon fluorescent. On choisit la technologie et la puissance, on allume, et la couleur évolue pendant la chauffe.">
<style>
:root{--bg:#e8ebef;--fg:#18202b;--mut:#556070;--card:#fff;--line:#c3cad4;--on:#1f4e8c;--ont:#fff;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#121821;--fg:#e8edf4;--mut:#9ba8ba;--card:#1c2430;--line:#354154;--on:#8fbcf5;--ont:#0d1520;color-scheme:dark}}
:root[data-theme=dark]{--bg:#121821;--fg:#e8edf4;--mut:#9ba8ba;--card:#1c2430;--line:#354154;--on:#8fbcf5;--ont:#0d1520;color-scheme:dark}
body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.45 system-ui,sans-serif}
main{max-width:880px;margin:auto;padding:16px;display:grid;gap:14px}
@media(min-width:720px){main{grid-template-columns:1fr 1fr}h1{grid-column:1/-1}}
h1{font-size:1.4rem;margin:0}
#scene{background:#05070b;border-radius:12px;overflow:hidden}
svg{display:block;width:100%;height:430px}
.row{display:flex;flex-wrap:wrap;gap:6px;margin:5px 0 12px}
button{font:inherit;color:var(--fg);background:var(--card);border:1px solid var(--line);border-radius:6px;padding:8px 11px;cursor:pointer}
button[aria-pressed=true]{background:var(--on);color:var(--ont);border-color:var(--on)}
#go{width:100%;font-weight:700;padding:13px}
dl{display:grid;grid-template-columns:1fr auto;gap:4px;margin:12px 0}dt{color:var(--mut)}dd{margin:0;font-variant-numeric:tabular-nums;text-align:right}
progress{width:100%;accent-color:var(--on)}
p{color:var(--mut);margin:8px 0}
</style>
</head>
<body>
<main>
<h1>Simulateur de lampes à décharge</h1>
<div>
 <div id="scene"><svg id="svg" viewBox="0 0 300 430" role="img" aria-label="Lampe"></svg></div>
 <p id="phase" aria-live="polite"></p>
 <label for="bar">Progression du démarrage (glissez pour avancer ou reculer)</label>
 <input type="range" id="bar" min="0" max="1" step="0.001" value="0" style="width:100%;margin:8px 0">
 <button id="pause" style="width:100%;margin-bottom:8px">Pause</button>
 <button id="go">Allumer</button>
</div>
<div>
 Technologie<div class="row" id="tech"></div>
 Puissance<div class="row" id="pow"></div>
 <div id="kBox"><label for="kel">Température de couleur : <b id="kv"></b></label><input type="range" id="kel" step="100" style="width:100%;margin:8px 0 12px"></div>
 <div id="glassBox">Ballon<div class="row" id="bal"></div></div>
 <div id="shapeBox">Forme de l’ampoule<div class="row" id="shape"></div></div>
 Vitesse du temps<div class="row" id="speed"></div>
  <dl><dt>Temps simulé</dt><dd id="t"></dd><dt>Flux lumineux (environ)</dt><dd id="flux"></dd><dt>Puissance absorbée par la lampe (environ)</dt><dd id="w"></dd><dt>Culot</dt><dd id="cap"></dd></dl>
 <p id="info"></p><p id="dur"></p>
 <p>Couleurs, durées et valeurs indicatives : elles varient selon le fabricant et l’appareillage.</p>
</div>
</main>
<script>
// étapes : [avancement, couleur, luminosité, description]
const T={
shp:{f:[2200,4400,6500,10500,17500,33000,56000,90000,130000],n:'SHP',p:[35,50,70,100,150,250,400,600,1000],lm:120,warm:120,re:25,info:'Sodium haute pression : brûleur en céramique, amorceur haute tension.',s:[[0,'#8fa6ff',.06,'Amorçage : lueur bleutée faible'],[.15,'#d9a0c8',.12,'Mercure et xénon : teinte rosée'],[.35,'#ff7a00',.35,'Sodium basse pression : orange monochrome'],[.65,'#ff9012',.75,'La pression monte, le spectre s’élargit'],[1,'#ff9e2a',1,'Régime établi : blanc doré']]},
cer:{f:[1700,3400,4700,7000,9500,14500,25000,42000],n:'Iodure céramique',p:[20,35,50,70,100,150,250,400],lm:100,k:[2700,4200,3000],warm:60,re:65,info:'Iodures métalliques à brûleur céramique : bon rendu des couleurs.',s:[[0,'#ffdcae',.18,'Tube à décharge blanc chaud'],[.2,'#ffdcae',.3,'Tube à décharge blanc chaud'],[.5,'#b8ffd8',.55,'Les iodures s’évaporent : reflets verts'],[.75,'#ffd9e0',.85,'Équilibrage des couleurs'],[1,'#ffe4c2',1,'Régime établi']]},
qtz:{f:[5800,8500,13000,20000,33000,55000,90000,200000],n:'Iodure quartz',p:[70,100,150,250,400,600,1000,2000],lm:90,k:[3000,6500,4200],warm:180,re:120,info:'Iodures métalliques à brûleur en quartz : teinte parfois variable avec l’âge.',s:[[0,'#ffdcae',.18,'Tube à décharge blanc chaud'],[.2,'#ffdcae',.3,'Tube à décharge blanc chaud'],[.5,'#6fffd0',.55,'Les iodures s’évaporent : bleu-vert'],[.75,'#d5ffd8',.85,'Blanchiment progressif'],[1,'#eef5ff',1,'Régime établi']]},
sox:{f:[1800,4600,8100,13500,22500,32000],n:'SOX',p:[18,35,55,90,135,180],lm:160,warm:600,re:0,info:'Sodium basse pression : tube en U, lumière presque monochromatique à 589 nm.',s:[[0,'#ff2f4f',.1,'Décharge dans le néon : rouge'],[.25,'#ff3b2a',.25,'Le tube en U rougit entièrement'],[.55,'#ff6a10',.5,'Le sodium commence à se vaporiser'],[.8,'#ff9200',.8,'Le jaune gagne le tube'],[1,'#ffae00',1,'Régime établi : jaune-orangé monochrome']]},
bf:{f:[1800,3800,6300,13000,22000,40000,58000,125000],n:'BF',p:[50,80,125,250,400,700,1000,2000],lm:52,warm:180,re:150,info:'Ballon fluorescent : vapeur de mercure haute pression avec poudre fluorescente.',s:[[0,'#ff7fbe',.16,'Amorçage : lueur rose'],[.14,'#f28ad0',.22,'Lueur rose'],[.3,'#5f8cff',.3,'Le mercure s’évapore : bleu'],[.65,'#a8e4ff',.7,'La poudre fluorescente renforce le flux'],[1,'#e4fff2',1,'Régime établi : blanc bleu-vert']]}};
const $=id=>document.getElementById(id);
let k='shp',w=150,shape='Ovoïde',clear=false,speed=10,on=false,x=0,cool=0,time=0,strike=0,last=performance.now(),paused=false,fl=9,hot=false,one=false,sx=false,wm=false,pf=9,prev=0;
function choices(id,list,cur,set){$(id).innerHTML='';list.forEach(([v,l])=>{const b=document.createElement('button');b.textContent=l;b.setAttribute('aria-pressed',v===cur);b.onclick=()=>set(v);$(id).append(b)})}
function reset(){paused=false;fl=9;hot=false;on=false;x=cool=time=0}
function ui(){
 choices('tech',Object.keys(T).map(i=>[i,T[i].n]),k,v=>{k=v;w=T[v].p[Math.floor(T[v].p.length/2)];reset();ui()});
 choices('pow',T[k].p.map(v=>[v,v+' W']),w,v=>{w=v;reset();ui()});
 const fixed=k==='sox'||k==='bf';$('shapeBox').hidden=fixed;
 choices('shape',[['Ovoïde','Ovoïde'],['Tubulaire','Tubulaire']],shape,v=>{shape=v;ui()});
 $('glassBox').hidden=k==='sox'||(k!=='bf'&&shape==='Tubulaire');
 choices('bal',[[false,'Poudré'],[true,'Clair']],clear,v=>{clear=v;ui()});
 choices('speed',[[1,'Réel'],[10,'×10'],[30,'×30']],speed,v=>{speed=v;ui()});
 $('info').textContent=T[k].info;
 $('cap').textContent=k==='sox'?'BY22d':w<100||(k==='bf'&&w===125)?'E27':'E40';
 const R=T[k].k;$('kBox').hidden=!R;
 if(R){const e=$('kel');e.min=R[0];e.max=R[1];e.value=R[2];$('kv').textContent=R[2]+' K';}
 draw();
}
// durées selon la puissance : les grosses lampes sont un peu plus lentes
function dur(v){return v}
function mn(v){const m=Math.floor(v/60),r=v%60;return m?m+' min'+(r?' '+r:''):v+' s'}
function qz(h,y,z,p){return `<path d="M143 ${y-p}H157V${y}H${150+h-4}L${150+h} ${y+5}V${z-5}L${150+h-4} ${z}H157V${z+p}H143V${z}H${150-h+4}L${150-h} ${z-5}V${y+5}L${150-h+4} ${y}H143Z" fill="#ffffff1c" stroke="#cfe0ee" stroke-width="1.3"/><path d="M150 ${y-p}V${y+9}M150 ${z+p}V${z-9}" stroke="#9aa3ad" stroke-width="1.8" fill="none"/>`}
// hauteur de référence (en pixels) selon la puissance
function taille(p){const P=[[20,105],[35,118],[50,130],[70,142],[80,148],[100,160],[125,170],[150,183],[250,218],[400,255],[600,285],[700,295],[1000,320],[2000,360]];let i=0;while(i<P.length-2&&p>P[i+1][0])i++;const[a,u]=P[i],[b,v]=P[i+1];return u+(v-u)*Math.max(0,Math.min(1,(p-a)/(b-a)))}
function cot(){const e40=w>=100&&!(k==='bf'&&w===125),cw=(e40?32:21.6),ch=(e40?38.4:25.6),sx=w>=2000?.92:w>=1000?.8:cw*1.25/44;return{e40,cw,ch,sx,b:425-ch}}
function draw(){
 const i=T[k].p.indexOf(w),n=i/(T[k].p.length-1),sc=w>=2000?1.14:w>=1000?1:.5+.65*(taille(w)-105)/180,W='stroke="#9aa3ad" stroke-width="1.8" fill="none"';
 const big=`translate(150 370) scale(${sc}) translate(-150 -370)`;
 const shell=(d,f)=>`<path d="${d}" fill="url(#glass)" stroke="#b7c6d6" stroke-opacity=".75" stroke-width="1.6"/>`;
 const coating=(d,o)=>`<g class="halo2"><path d="${d}" fill="url(#vol)" opacity="${o}"/><path class="coat" d="${d}" fill="url(#lit)" opacity="0" data-m="${o}"/></g>`;
 const shine='<path d="M92 135C98 105 112 88 130 79" stroke="#fff" stroke-opacity=".35" stroke-width="7" fill="none" stroke-linecap="round"/>';
 const mark=(t,y)=>`<text x="150" y="${y}" text-anchor="middle" font-size="10" fill="#6c757e">${t} ${w} W</text>`;
 let body,cap;
 if(k==='sox'){
  const h={18:150,35:180,55:215,90:255,135:305,180:350}[w],top=368-h;
  const d=`M124 368V${top+30}C124 ${top+8} 138 ${top} 146 ${top}L148 ${top-7}H152L154 ${top}C162 ${top} 176 ${top+8} 176 ${top+30}V368Z`;
  const u=`M139 345V${top+40}a11 11 0 0 1 22 0V345`;
  body=`<path class="sh" d="M150 ${top+38}V338" fill="none" stroke-width="${58+30*n}" stroke-linecap="round" opacity="0" style="filter:blur(${16+8*n}px)"/>`+shell(d)+`<path d="${u}" stroke="#b7c6d6" stroke-opacity=".35" stroke-width="15" fill="none" stroke-linecap="round"/><path class="arc" d="${u}" stroke-width="11" fill="none" stroke-linecap="round"/><linearGradient id="sg" gradientUnits="userSpaceOnUse" x1="0" y1="348" x2="0" y2="${top+29}">${[1,.95,.75,.45,.18,0].map(o=>`<stop class="so" offset="0" stop-opacity="${o}"/>`).join('')}</linearGradient><path class="na" d="${u}" stroke="url(#sg)" stroke-width="11" fill="none" opacity="0"/><radialGradient id="eg"><stop offset="0" stop-color="#ffc040"/><stop offset="1" stop-color="#ff9000" stop-opacity="0"/></radialGradient><ellipse class="el" cx="139" cy="335" rx="10" ry="22" fill="url(#eg)" opacity="0"/><ellipse class="el" cx="161" cy="335" rx="10" ry="22" fill="url(#eg)" opacity="0"/>${[139,161].map(cx=>`<ellipse class="vf" cx="${cx}" cy="337" rx="3.5" ry="6" fill="#b45cff" opacity="0" style="filter:drop-shadow(0 0 3px #b45cff)"/>`).join('')}`;
  body+=`<path d="M139 345V368M161 345V368" ${W}/><path d="M132 368L138 350H162L168 368" ${W}/><path d="M133 ${top+12}V${h+top-20}" stroke="#fff" stroke-opacity=".18" stroke-width="4"/>`+mark('SOX',362);
  cap='<path d="M121 368H179V400L170 408H130L121 400Z" fill="url(#metal)"/><path d="M121 374H179" stroke="#555b63"/><rect x="113" y="385" width="8" height="7" rx="2" fill="#aeb4bc"/><rect x="179" y="385" width="8" height="7" rx="2" fill="#aeb4bc"/><rect x="134" y="408" width="32" height="6" fill="#222"/><circle cx="142" cy="416" r="4" fill="#c9ced5"/><circle cx="158" cy="416" r="4" fill="#c9ced5"/>';
 }else{
  const bf=k==='bf',tub=shape==='Tubulaire'&&!bf;
  const wide=w>=1000,d=tub?(wide?'M128 370V345C128 325 106 305 106 265V118C106 80 126 58 150 58C174 58 194 80 194 118V265C194 305 172 325 172 345V370Z':'M128 370V90C128 76 137 60 150 60C163 60 172 70 172 90V370Z'):'M128 370V348C128 312 72 262 72 172C72 105 103 62 150 62S228 105 228 172C228 262 172 312 172 348V370Z';
  let t=`<path d="M136 370L143 338V326H157V338L164 370" fill="#ffffff18" stroke="#b7c6d6" stroke-opacity=".6"/>`;
  if(!bf){
   const len={shp:100+55*n,cer:34,qtz:84}[k],wd={shp:10,cer:26,qtz:30}[k],y=190-len/2,z=y+len;
   t+=`<path d="M146 370V${z+28}L150 ${z+18}V${z}" ${W}/><path d="M154 370V338C154 316 183 322 183 294V100Q183 72 150 70V${y}M150 70V62M142 66L150 62L158 66" ${W}/>`;
   if(k==='cer')t+=`<rect x="147" y="${y-24}" width="6" height="${len+48}" rx="2" class="tube" fill="#e9e2d2" opacity=".7"/><ellipse cx="150" cy="190" rx="14" ry="18" class="tube" fill="#e9e2d2" fill-opacity=".3" stroke="#e9e2d2"/>`;
   else if(k==='qtz')t+=qz(wd*.4,y,z,18);
   else t+=`<rect x="145" y="${y}" width="10" height="${len}" rx="3" class="tube" fill="#e9e2d2" fill-opacity=".35" stroke="#e9e2d2" stroke-opacity=".7"/><path d="M143 ${y}h14M143 ${z}h14" stroke="#aeb4bc" stroke-width="7"/>`;
   t+=`<path class="arc" d="M150 ${k==='cer'?180:y+10}V${k==='cer'?200:z-10}" stroke-width="${wd*.55}" stroke-linecap="round"/>`;
  }else t+=`<rect class="arc" x="142" y="130" width="16" height="125" rx="8" stroke-width="2"/>`;
  if(tub&&!wide)t=`<g transform="translate(150 0) scale(.6 1) translate(-150 0)">${t}</g>`;
  const C=cot(),place=tub?`translate(150 ${C.b}) scale(${C.sx} ${sc}) translate(-150 -370)`:big;
  body=`<g transform="${place}"><g transform="${tub?`translate(0 370) scale(1 ${wide?.92:.58}) translate(0 -370)`:''}">${shell(d)}${t}${tub?`<path d="M${wide?118:134} 110V${wide?260:320}" stroke="#fff" stroke-opacity=".22" stroke-width="6" stroke-linecap="round"/>`:coating(d,bf?.97:.5)+shine}</g></g>`+(tub?mark({shp:'SON',cer:'CDM',qtz:'HPI'}[k]+'-T',C.b-22):'');
  cap=`<g transform="translate(150 ${C.b}) scale(${C.cw/46} ${C.ch/55}) translate(-150 -368)"><path d="M127 368H173V376q6 3.5 0 7q6 3.5 0 7q6 3.5 0 7q4 3 -2 6L163 409H137L129 403q-6-3 -2-6q-6-3.5 0-7q-6-3.5 0-7q-6-3.5 0-7Z" fill="url(#metal)"/><path d="M128 383L172 380M128 390L172 387M129 397L171 394" stroke="#5b616a" stroke-width="1.5"/><path d="M137 409H163L156 419H144Z" fill="#1d1f23"/><ellipse cx="150" cy="420" rx="7" ry="3" fill="#c9ced5"/></g>`;
 }
 if(k==='bf'||(k!=='sox'&&shape!=='Tubulaire')){
  // diamètre et longueur approximatifs en mm selon la puissance
  const H=taille(w),px=.8,D=(k==='bf'?.43:.42),e40=w>=100&&!(k==='bf'&&w===125),cw=(e40?40:27)*px,ch=(e40?48:32)*px;
  const b=425-ch,t=425-H,G=b-t,R=D*H/2,nk=cw*.56,p=(x,f)=>`${150+x} ${t+f*G}`;
  const d=k==='bf'?`M${p(-nk,1)}V${t+.86*G}C${p(-nk,.72)} ${p(-R,.62)} ${p(-R,.36)}C${p(-R,.165)} ${p(-R*.49,0)} ${p(0,0)}C${p(R*.49,0)} ${p(R,.165)} ${p(R,.36)}C${p(R,.62)} ${p(nk,.72)} ${p(nk,.86)}V${b}Z`:`M${p(-nk,1)}V${t+.88*G}C${p(-nk,.76)} ${p(-R,.66)} ${p(-R,.38)}C${p(-R,.16)} ${p(-R*.6,0)} ${p(0,0)}C${p(R*.6,0)} ${p(R,.16)} ${p(R,.38)}C${p(R,.66)} ${p(nk,.76)} ${p(nk,.88)}V${b}Z`;
  const tx=w>=1000?1:.6,tw=10*tx*cot().sx,len=k==='shp'?Math.min(G*.6,(100+55*n)*(w>=1000?.92:.58)*sc):G*(k==='cer'?.14:.3),y=t+.4*G-len/2,z=y+len,q=R*(k==='cer'?.2:.24),W2='stroke="#9aa3ad" stroke-width="1.8" fill="none"';
  const inside=k==='bf'&&!clear?`<rect class="arc" x="${150-R*.16}" y="${t+.2*G}" width="${R*.32}" height="${G*.42}" rx="${R*.16}" stroke-width="2"/>`
   :`<path d="M144 ${b}V${z+16}L150 ${z+10}V${z}" ${W2}/><path d="M154 ${b}V${t+.84*G}C154 ${t+.72*G} ${150+q+10} ${t+.74*G} ${150+q+10} ${t+.6*G}V${t+.2*G}Q${150+q+10} ${t+.07*G} 150 ${t+.07*G}V${y}M150 ${t+.07*G}V${t+.012*G}M142 ${t+.03*G}L150 ${t+.012*G}L158 ${t+.03*G}" ${W2}/>`+(k==='shp'?`<rect x="${150-tw/2}" y="${y}" width="${tw}" height="${len}" rx="2" class="tube" fill="#e9e2d2" fill-opacity=".3" stroke="#e9e2d2"/>`:k==='bf'?`<g transform="translate(150 0) scale(${Math.min(1.3,R/48)} 1) translate(-150 0)">${qz(9,y,z,10*Math.min(1,R/48))}</g>`:k==='qtz'?qz(Math.max(9,q*.8),y,z,10):`<ellipse cx="150" cy="${t+.4*G}" rx="${q}" ry="${len/2}" class="tube" fill="#e9e2d2" fill-opacity=".3" stroke="#e9e2d2"/>`)+`<path class="arc" d="M150 ${k==='shp'?y+10*len/(100+55*n):y+len*.22}V${k==='shp'?z-10*len/(100+55*n):z-len*.22}" stroke-width="${k==='shp'?tw*.55:q*.6}" stroke-linecap="${k==='shp'?'butt':'round'}"/>`+(k==='shp'?`<path d="M${150-tw*.7} ${y}h${tw*1.4}M${150-tw*.7} ${z}h${tw*1.4}" stroke="#aeb4bc" stroke-width="${7*(w>=1000?.92:.58)*sc}"/>`:'');
  body=shell(d)+inside+(clear?'':coating(d,.97))
   +`<path d="M${p(-R*.76,.34)}C${p(-R*.74,.17)} ${p(-R*.5,.07)} ${p(-R*.22,.055)}" stroke="#fff" stroke-opacity=".4" stroke-width="${R*.11}" fill="none" stroke-linecap="round"/>`
   +`<path d="M${p(-nk,.92)}H${150+nk}" stroke="#8d99aa" stroke-width="1.5"/>`+mark({shp:'SON',bf:'HPL',cer:'CDM',qtz:'HPI'}[k],t+.15*G);
  cap=`<g transform="translate(150 ${b}) scale(${cw/46} ${ch/55}) translate(-150 -368)"><path d="M127 368H173V376q6 3.5 0 7q6 3.5 0 7q6 3.5 0 7q4 3 -2 6L163 409H137L129 403q-6-3 -2-6q-6-3.5 0-7q-6-3.5 0-7q-6-3.5 0-7Z" fill="url(#metal)"/><path d="M128 383L172 380M128 390L172 387M129 397L171 394" stroke="#5b616a" stroke-width="1.5"/><path d="M137 409H163L156 419H144Z" fill="#1d1f23"/><ellipse cx="150" cy="420" rx="7" ry="3" fill="#c9ced5"/></g>`;
 }
 const grad=(id,x)=>`<linearGradient id="${id}">${x.map(([o,c,a=1])=>`<stop offset="${o}" stop-color="${c}" stop-opacity="${a}"/>`).join('')}</linearGradient>`;
 $('svg').innerHTML=`<defs>${grad('metal',[[0,'#555b63'],[.3,'#e3e6ea'],[.55,'#9aa0a9'],[1,'#4a4f57']])}${grad('glass',[[0,'#cfe4ff',.28],[.18,'#cfe4ff',.04],[.82,'#cfe4ff',.03],[1,'#cfe4ff',.2]])}<radialGradient id="vol" cx=".38" cy=".35" r=".75"><stop offset="0" stop-color="#f4f5f2"/><stop offset=".65" stop-color="#d3d6d3"/><stop offset="1" stop-color="#878e90"/></radialGradient><radialGradient id="lit" cx=".5" cy=".42" r=".65"><stop offset="0" stop-color="${k==='shp'?'#ffd08a':'#fff'}"/><stop offset=".45" class="c"/><stop offset="1" class="c" stop-opacity=".75"/></radialGradient><radialGradient id="g"><stop offset="0" class="c"/><stop offset=".28" class="c" stop-opacity=".85"/><stop offset=".6" class="c" stop-opacity=".35"/><stop offset="1" class="c" stop-opacity="0"/></radialGradient></defs><ellipse id="halo" cx="150" cy="200" rx="190" ry="240" fill="url(#g)"/>${body}${cap}`;
 const tb=k==='bf'?clear:(shape==='Tubulaire'||clear)&&k!=='sox',svg=$('svg'),arc=svg.querySelector('.arc');
 const r=arc.getBoundingClientRect(),pt=svg.createSVGPoint();pt.x=r.left+r.width/2;pt.y=r.top+r.height/2;
 const c=pt.matrixTransform(svg.getScreenCTM().inverse()),pw=Math.cbrt(T[k].f[T[k].p.indexOf(w)]/200000),h=$('halo');
 h.setAttribute('cy',c.y);h.setAttribute('rx',30+230*pw);const half=r.height/svg.getScreenCTM().a/2;h.setAttribute('ry',Math.max(36+275*pw,half*2.4));h.dataset.k=.8+.2*pw;
 if(tb){const m=k==='shp'?(shape==='Tubulaire'?1.6:1):1.8;arc.style.strokeWidth=parseFloat(arc.getAttribute('stroke-width'))*m;const n=arc.cloneNode();n.setAttribute('class','core');n.style.cssText=`stroke:${k==='shp'?'#fff3d6':k==='bf'?'#cfe5ff':'#fff'};stroke-width:${arc.getAttribute('stroke-width')*(k==='shp'?1.15:.8)};opacity:0;fill:none`;arc.after(n)}
 $('dur').textContent=`Chauffe complète : environ ${mn(dur(T[k].warm))}. Réamorçage à chaud : ${T[k].re?'environ '+mn(T[k].re):'instantané'}.`;
}
function mix(a,b,f){return'#'+[1,3,5].map(i=>{const u=parseInt(a.substr(i,2),16),v=parseInt(b.substr(i,2),16);return Math.round(u+(v-u)*f).toString(16).padStart(2,'0')}).join('')}
function kelvin(t){const P=[[2700,'#ffb46b'],[3000,'#ffc78a'],[4200,'#fff0dc'],[5000,'#fffaf4'],[6500,'#cfe0ff']];let i=0;while(i<3&&t>P[i+1][0])i++;return mix(P[i][1],P[i+1][1],(t-P[i][0])/(P[i+1][0]-P[i][0]))}
$('kel').oninput=e=>$('kv').textContent=e.target.value+' K';
let fz=[];
// rafales tirées au hasard ; elles deviennent continues à la fin pour enchaîner avec le redémarrage
function eclats(){const r=(a,b)=>a+Math.random()*(b-a),L=[];let t=r(.02,.15);while(t<10){for(let n=Math.floor(r(4,11));n>0&&t<10;n--){const d=r(.03,.13);L.push([t,d,.2+.7*Math.random()**1.5,['#2fe6e0','#45f0ea','#25cfe8'][Math.floor(r(0,3))]]);t+=d+r(.025,.09)}t+=t<7.8?r(.12,.8):r(.02,.06)}return L}
function amorce(mode,lum){const svg=$('svg'),a=svg.querySelector('.arc');let m=svg.querySelector('.mini');
 if(!mode){if(m){m.remove();svg.querySelectorAll('.arc,.core').forEach(e=>e.removeAttribute('clip-path'))}return}
 const tub=shape==='Tubulaire'&&k!=='bf',poudre=k==='bf'?!clear:!tub&&!clear,shp=mode==='shp';
 const col=shp?'#ffffff':k==='bf'&&!clear?'#ff7fc4':'#3ff2ea',gw=4+taille(w)/50;
 if(!m){const NS='http://www.w3.org/2000/svg';m=document.createElementNS(NS,'g');m.setAttribute('class','mini');
  for(const[sw,op,fl_]of[[gw*(shp?2.4:1.6),shp?.55:.4,3],[shp?gw*.7:1.8,shp?.9:1,0]]){const p=document.createElementNS(NS,'path');p.setAttribute('vector-effect','non-scaling-stroke');p.style.cssText=`fill:none;stroke:${col};stroke-width:${sw};stroke-opacity:${op};stroke-linecap:round;filter:${fl_?'blur('+fl_+'px)':'drop-shadow(0 0 5px '+col+')'}`;m.append(p)}
  a.parentNode.append(m)}
 const b=a.getBBox(),ext=b.height*(a.tagName==='rect'?0:shp?.08:tub?(k==='cer'?.25:.08):.32),y=b.y-ext,h=b.height+2*ext,cx=b.x+b.width/2;
 const droit=`M${cx} ${y}V${y+h}`;let z=`M${cx} ${y}`;for(let i=1;i<8;i++)z+=`L${cx+(Math.random()-.5)*5} ${y+h*i/8}`;
 m.firstChild.setAttribute('d',droit);m.lastChild.setAttribute('d',shp?droit:z+`L${cx} ${y+h}`);
 m.style.opacity=k==='bf'&&poudre?0:(poudre?(shp?.85:.3+.7*lum):1)*(shp?.15+.85*Math.random():lum?1:.7+.15*Math.random());
 if(!shp){m.firstChild.style.strokeWidth=gw*(1.4+2.2*lum);m.firstChild.style.strokeOpacity=lum?1:.45;
  m.lastChild.style.stroke=k==='bf'&&!clear?'#ffc0e0':lum?'#ffffff':'#4fd8d2';m.lastChild.style.strokeWidth=1.8+3.5*lum;
  a.style.opacity=lum*.6;a.style.filter=lum?`drop-shadow(0 0 ${14*lum}px #3ff2ea)`:'none';if(!lum)a.style.opacity=.6}
 // lueur SHP : exactement à l'intérieur du brûleur
 if(shp){const t=svg.querySelector('.tube'),r=t.getBBox(),w_px=t.getBoundingClientRect().width;
  for(const p of m.children){p.setAttribute('d',`M${r.x+r.width/2} ${r.y+1}V${r.y+r.height-1}`);p.style.filter='none';p.style.strokeLinecap='butt'}
  m.firstChild.style.strokeWidth=w_px*.85;m.lastChild.style.strokeWidth=w_px*.45;
  a.style.stroke='#55565c';t.style.fillOpacity=.15}
 $('halo').style.opacity=0;
 svg.querySelectorAll('.halo2').forEach(e=>e.style.filter='none');
 svg.querySelectorAll('.coat').forEach(e=>e.style.opacity*=k==='bf'&&!clear?.3:0);
 decoupe(m,a);
 if(k==='cer'){a.style.opacity=0;svg.querySelectorAll('.core').forEach(e=>e.style.opacity=0);svg.querySelectorAll('.tube').forEach(e=>{e.style.fill='#f7f4ec';e.style.fillOpacity=1});if(!lum)m.style.opacity*=.45}
 else if(!shp&&!lum){a.style.stroke='#1d4a52';svg.querySelectorAll('.tube').forEach(e=>e.style.fillOpacity=.25)}}
function decoupe(m,a){const svg=$('svg'),t=svg.querySelector(k==='cer'?'ellipse.tube':k==='shp'?'rect.tube':'path[stroke="#cfe0ee"]');
 a.style.filter='none';if(!t){m.removeAttribute('clip-path');return}
 let c=svg.querySelector('#tc');const NS='http://www.w3.org/2000/svg';
 if(!c){c=document.createElementNS(NS,'clipPath');c.id='tc';c.append(document.createElementNS(NS,'rect'),document.createElementNS(NS,'rect'));svg.append(c)}
 const r=t.getBoundingClientRect(),inv=m.parentNode.getScreenCTM().inverse(),pt=(x,y)=>new DOMPoint(x,y).matrixTransform(inv),p=pt(r.left,r.top),q=pt(r.right,r.bottom),W=q.x-p.x,H=q.y-p.y,rond=k==='cer';
 for(const[n,v]of[['x',p.x],['y',p.y],['width',W],['height',H],['rx',rond?W/2:W*.25],['ry',rond?H/2:W*.25]])c.firstChild.setAttribute(n,v);
 m.setAttribute('clip-path','url(#tc)');const sw=0,b=a.getBBox();
 for(const[n,v]of[['x',b.x-sw/2],['y',b.y-sw/2],['width',sw],['height',sw?b.height+sw:0],['rx',sw/2],['ry',sw/2]])c.lastChild.setAttribute(n,v);
 if(k!=='cer')svg.querySelectorAll('.arc,.core').forEach(e=>e.setAttribute('clip-path','url(#tc)'))}
function frame(now){
 const dt=Math.min((now-last)/1000,.1)*(paused?0:speed),L=T[k],rd=paused?0:Math.min((now-last)/1000,.1);last=now;
 if(on&&cool<=0){if(hot){hot=false;if(x<.3){x=0;wm=false}else{x=k==='bf'?Math.max(.3,x*.5):x*(k==='shp'?.7:.5);one=k!=='shp'}}fl+=rd;x=Math.min(1,x+((one&&fl<10)||(k==='shp'&&wm&&fl<7.22)?0:dt/dur(L.warm)));time+=dt}
 else{cool=Math.max(0,cool-dt);x=Math.max(0,x-dt/300)}
 if(k==='cer'&&on&&cool<=0){if(prev<.5&&x>=.5&&x-prev<.1)pf=0;if(pf<6){x=Math.min(x,.5);pf+=rd}}
 prev=x;
 const S=k==='bf'&&clear?[[0,'#45d9d0',.16,'Amorçage : bleu turquoise'],[.3,'#55c8f5',.3,'Le mercure s’évapore : bleu turquoise'],[.65,'#7fd2fa',.7,'La pression monte'],[1,'#9ccaff',1,'Régime établi : blanc bleuté']]:L.s;
 let j=0;while(j<S.length-2&&x>S[j+1][0])j++;
 const a=S[j],b=S[j+1],f=(x-a[0])/(b[0]-a[0]);let col=mix(a[1],L.k&&j===L.s.length-2?kelvin(+$('kel').value):b[1],Math.min(f,1));
 let lum=on&&cool<=0?a[2]+(b[2]-a[2])*f:0;
 // flashs d'amorçage : aucun en SOX, un seul en SHP, plusieurs couleurs en iodures et BF
 const f0=k==='shp'&&wm?fl-7:fl;
 const starting=on&&cool<=0&&k!=='sox'&&f0>=0&&f0<(one?10:k==='shp'?.22:k==='bf'&&!clear&&!wm?.9:.36);
 if(starting){
  if(k==='bf'&&!clear&&!wm){const t=Math.max(0,(fl-.55)/.35),alt=Math.floor(fl/.06)%2?'#a95cff':'#ff6fbb';col=mix(alt,col,t);lum=.45*(1-t)+lum*t}
  else if(one){const e=fz.find(([t,d])=>fl>=t&&fl<t+d);lum=!e?0:k==='bf'?e[2]*(1-.75*(fl-e[0])/e[1]):Math.min(1,(.55+e[2])*(1-.35*(fl-e[0])/e[1]));col=e?(k==='bf'&&!clear?'#5f8cff':e[3]):col}
  else if(k==='bf'){const p=(fl/.12)%1<.4?1:0;lum=.65*p;col=clear?mix('#45d9d0','#d0fffb',p):mix('#ff7fbe','#ffd6ee',p)}
  else if(k==='shp'){const p=Math.sin(Math.PI*Math.min(1,f0/.22));lum=Math.max(lum,p);col=mix(col,'#ffffff',p*.85)}
  else{const c=['#b27bff','#5fd0ff','#ffffff','#7dffb0','#ff9ad5'],m=Math.floor(fl/.12),p=(fl/.12)%1<.4?1:0;lum=.45*p;col=m%2?'#8fd8ff':'#a6ffb8'}
 }
 if(sx&&on&&fl<.8)lum*=1-.45*Math.abs(Math.sin(Math.PI*fl*3.75));
 if(k==='cer'&&on&&cool<=0&&pf<6&&pf%2.5<.25){const p=Math.sin(Math.PI*(pf%2.5)/.25);col=mix(col,'#ff5fb0',p*.9);lum=Math.min(1,lum+.12*p)}
 if(k==='shp'&&wm&&on&&cool<=0&&fl<7)lum=0;
 const q=s=>$('svg').querySelectorAll(s);
 // orange aux électrodes, montée lente jusqu'au tiers, puis tout le tube s'uniformise
 const ease=t=>{t=Math.max(0,Math.min(1,t));return t*t*(3-2*t)},o=x,vio=!sx&&fl<.1,na=.08+.25*ease(o/.5),uni=ease((o-.45)/.55),nc=mix('#ff9000',col,uni);
 q('.so').forEach((e,i)=>{e.setAttribute('offset',[0,.4,.75,1.1,1.5,1.95][i]*na);e.style.stopColor=nc});
 q('.na').forEach(e=>e.style.opacity=lum?Math.min(1,.65+lum):0);
 q('.el').forEach(e=>e.style.opacity=lum?1-uni:0);
 q('.vf').forEach(e=>e.style.opacity=lum&&vio?1:0);
 q('.tube').forEach(e=>{e.style.fill=lum?'#e9e2d2':'#f7f4ec';e.style.fillOpacity=lum?.3:1});
 q('.c').forEach(e=>e.style.stopColor=k==='sox'?mix(col,'#ff9000',(1-uni)*Math.min(.3,o*3)):col);
 $('halo').style.opacity=Math.min(1,lum*1.1)*$('halo').dataset.k;
 q('.sh').forEach(e=>{e.style.stroke=col;e.style.opacity=lum*.75});
 q('.core').forEach(e=>e.style.opacity=lum*.95);
 q('.arc').forEach(e=>{e.style.stroke=lum?(k==='shp'?mix(col,'#fff6e0',.8):col):(k==='shp'||k==='cer')?'#f7f4ec':'#39424f';e.style.opacity=lum?.45+.55*lum:1;e.style.filter=lum?(k==='shp'?`drop-shadow(0 0 ${8*lum}px #fff0d0) drop-shadow(0 0 ${18*lum}px #ffe2b8)`:`drop-shadow(0 0 ${4+22*lum}px ${col})`):'none'});
 q('.coat').forEach(e=>e.style.opacity=(lum?.2+.8*lum:0)*e.dataset.m);
 q('.halo2').forEach(e=>e.style.filter=lum?`drop-shadow(0 0 ${30*lum}px ${col})`:'none');
 if(k==='cer'&&!lum)q('.arc').forEach(e=>e.style.opacity=0);
 $('phase').textContent=!on?(cool>0?`Éteinte, encore chaude (${Math.ceil(cool)} s)`:'Éteinte'):cool>0?`Réamorçage à chaud impossible, attendez ${Math.ceil(cool)} s`:starting?'Flash d’amorçage':(x>=1?b:a)[3];
 $('bar').value=x;
 $('t').textContent=`${Math.floor(time/60)} min ${String(Math.floor(time%60)).padStart(2,'0')} s`;
 $('flux').textContent=Math.round(lum*L.f[L.p.indexOf(w)]).toLocaleString('fr-FR')+' lm';
 $('w').textContent=(on&&cool<=0?Math.round(w*(.5+.5*x)):0)+' W';
 $('pause').textContent=paused?'Reprendre':'Pause';
 $('go').textContent=on?'Éteindre':'Allumer';
 amorce(on&&cool<=0?(one&&fl<10?'arc':k==='shp'&&wm&&fl<7?'shp':''):'',lum);
 requestAnimationFrame(frame);
}
$('pause').onclick=()=>paused=!paused;
$('bar').oninput=e=>{pf=9;one=false;wm=false;on=true;fl=9;hot=false;cool=0;x=+e.target.value;time=Math.max(3,x*dur(T[k].warm))};
$('go').onclick=()=>{paused=false;if(on){if(x>.2&&cool<=0)cool=dur(T[k].re)*x;on=false}else{on=true;time=0;fl=0;one=false;hot=x>0&&k!=='sox';sx=k==='sox'&&x>0;wm=x>0;fz=eclats();pf=9}};
ui();requestAnimationFrame(frame);
</script>
</body>
</html>
