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
 <button id="pause" style="width:100%">Pause</button>
</div>
<div>
 Technologie<div class="row" id="tech"></div>
 Puissance<div class="row" id="pow"></div>
 <div id="kBox"><label for="kel">Température de couleur : <b id="kv"></b></label><input type="range" id="kel" step="100" style="width:100%;margin:8px 0 12px"></div>
 <div id="shapeBox">Forme de l’ampoule<div class="row" id="shape"></div></div>
 Vitesse du temps<div class="row" id="speed"></div>
 <button id="go">Allumer</button>
 <dl><dt>Temps simulé</dt><dd id="t"></dd><dt>Flux lumineux (environ)</dt><dd id="flux"></dd><dt>Puissance absorbée par la lampe (environ)</dt><dd id="w"></dd><dt>Culot</dt><dd id="cap"></dd></dl>
 <p id="info"></p>
 <p>Couleurs, durées et valeurs indicatives : elles varient selon le fabricant et l’appareillage.</p>
</div>
</main>
<script>
// étapes : [avancement, couleur, luminosité, description]
const T={
shp:{n:'SHP',p:[35,50,70,100,150,250,400,600,1000],lm:120,warm:300,re:60,info:'Sodium haute pression : brûleur en céramique, amorceur haute tension.',s:[[0,'#8fa6ff',.06,'Amorçage : lueur bleutée faible'],[.15,'#d9a0c8',.12,'Mercure et xénon : teinte rosée'],[.35,'#ff7a00',.35,'Sodium basse pression : orange monochrome'],[.65,'#ffa526',.75,'La pression monte, le spectre s’élargit'],[1,'#ffc070',1,'Régime établi : blanc doré']]},
cer:{n:'Iodure céramique',p:[20,35,50,70,100,150,250,400],lm:100,k:[2700,4200,3000],warm:150,re:600,info:'Iodures métalliques à brûleur céramique : bon rendu des couleurs.',s:[[0,'#a9a0ff',.05,'Amorçage de l’argon'],[.2,'#7fb0ff',.2,'Vapeur de mercure : bleuté'],[.5,'#b8ffd8',.55,'Les iodures s’évaporent : reflets verts'],[.75,'#ffd9e0',.85,'Équilibrage des couleurs'],[1,'#ffe4c2',1,'Régime établi']]},
qtz:{n:'Iodure quartz',p:[70,100,150,250,400,600,1000,2000],lm:90,k:[3000,6500,4200],warm:240,re:720,info:'Iodures métalliques à brûleur en quartz : teinte parfois variable avec l’âge.',s:[[0,'#9b7bff',.05,'Amorçage : violet'],[.2,'#4f7dff',.2,'Arc au mercure : bleu'],[.5,'#6fffd0',.55,'Les iodures s’évaporent : bleu-vert'],[.75,'#d5ffd8',.85,'Blanchiment progressif'],[1,'#eef5ff',1,'Régime établi']]},
sox:{n:'SOX',p:[18,35,55,90,135,180],lm:160,warm:600,re:30,info:'Sodium basse pression : tube en U, lumière presque monochromatique à 589 nm.',s:[[0,'#ff2f4f',.1,'Décharge dans le néon : rouge'],[.25,'#ff3b2a',.25,'Le tube en U rougit entièrement'],[.55,'#ff6a10',.5,'Le sodium commence à se vaporiser'],[.8,'#ff9200',.8,'Le jaune gagne le tube'],[1,'#ffae00',1,'Régime établi : jaune-orangé monochrome']]},
bf:{n:'BF',p:[50,80,125,250,400,700,1000,2000],lm:52,warm:270,re:420,info:'Ballon fluorescent : vapeur de mercure haute pression avec poudre fluorescente.',s:[[0,'#8d6bff',.08,'Amorçage par électrode auxiliaire : violet'],[.3,'#5f8cff',.3,'Le mercure s’évapore : bleu'],[.65,'#a8e4ff',.7,'La poudre fluorescente renforce le flux'],[1,'#e4fff2',1,'Régime établi : blanc bleu-vert']]}};
const $=id=>document.getElementById(id);
let k='shp',w=150,shape='Ovoïde',speed=10,on=false,x=0,cool=0,time=0,strike=0,last=performance.now(),paused=false;
function choices(id,list,cur,set){$(id).innerHTML='';list.forEach(([v,l])=>{const b=document.createElement('button');b.textContent=l;b.setAttribute('aria-pressed',v===cur);b.onclick=()=>set(v);$(id).append(b)})}
function reset(){paused=false;on=false;x=cool=time=0}
function ui(){
 choices('tech',Object.keys(T).map(i=>[i,T[i].n]),k,v=>{k=v;w=T[v].p[Math.floor(T[v].p.length/2)];reset();ui()});
 choices('pow',T[k].p.map(v=>[v,v+' W']),w,v=>{w=v;reset();ui()});
 const fixed=k==='sox'||k==='bf';$('shapeBox').hidden=fixed;
 choices('shape',[['Ovoïde','Ovoïde'],['Tubulaire','Tubulaire']],shape,v=>{shape=v;ui()});
 choices('speed',[[1,'Réel'],[10,'×10'],[30,'×30']],speed,v=>{speed=v;ui()});
 $('info').textContent=T[k].info;
 $('cap').textContent=k==='sox'?'BY22d':w<={shp:70,bf:125,cer:150,qtz:150}[k]?'E27 (indicatif)':'E40 (indicatif)';
 const R=T[k].k;$('kBox').hidden=!R;
 if(R){const e=$('kel');e.min=R[0];e.max=R[1];e.value=R[2];$('kv').textContent=R[2]+' K';}
 draw();
}
function draw(){
 const i=T[k].p.indexOf(w),s=.68+.32*i/(T[k].p.length-1),stroke='stroke="#8d99aa" stroke-width="2"';
 let glass,inner,coat='';
 if(k==='sox'){
  const h=170+170*i/5,top=370-h;
  glass=`<path d="M122 370V${top+28}a28 28 0 0 1 56 0V370Z" ${stroke} fill="#ffffff08"/>`;
  inner=`<path class="arc" d="M137 362V${top+38}a13 13 0 0 1 26 0V362" fill="none" stroke-width="11" stroke-linecap="round"/>`;
 }else{
  const tub=shape==='Tubulaire'&&k!=='bf';
  const d=k==='bf'?'M126 370V345C126 305 72 258 72 172C72 105 103 62 150 62S228 105 228 172C228 258 174 305 174 345V370Z':tub?'M128 370V335L118 315V100Q118 60 150 60T182 100V315L172 335V370Z':'M128 370V340C122 300 70 250 70 170C70 100 105 60 150 60S230 100 230 170C230 250 178 300 172 340V370Z';
  const big=`translate(150 370) scale(${s}) translate(-150 -370)`;
  glass=`<g transform="${big}"><path d="${d}" ${stroke} fill="#ffffff08"/></g>`;
  if(k==='bf')coat=`<g transform="${big}"><g class="halo2"><path d="${d}" fill="url(#vol)"/><path class="coat" d="${d}" fill="url(#lit)" opacity="0"/></g><rect x="139" y="145" width="22" height="115" rx="11" fill="#000" opacity=".05"/><ellipse cx="108" cy="132" rx="11" ry="42" transform="rotate(28 108 132)" fill="#fff" opacity=".35"/><text x="150" y="95" text-anchor="middle" font-size="11" fill="#59616a">HPL ${w} W</text><path d="M126 352H174" stroke="#8d99aa" stroke-width="2"/></g>`;
  const len={shp:130,cer:36,qtz:80,bf:90}[k],wd={shp:10,cer:24,qtz:28,bf:20}[k],y=195-len/2;
  inner=`<g transform="${big}"><path d="M140 370V${y+len+20}L150 ${y+len}M160 370V${y+len+30}H185V${y-20}H150V${y}" fill="none" ${stroke}/><rect x="${150-wd/2}" y="${y}" width="${wd}" height="${len}" rx="${wd/2}" ${stroke} fill="#ffffff14"/><path class="arc" d="M150 ${y+8}V${y+len-8}" stroke-width="${wd*.6}" stroke-linecap="round"/></g>`;
 }
 const cap=k==='sox'?'<rect x="124" y="370" width="52" height="38" rx="4" fill="#8b8f96"/>':'<path d="M126 370h48v34l-12 12h-24l-12-12Z" fill="#8b8f96"/><path d="M126 379h48M126 389h48M126 399h48" stroke="#565b63" stroke-width="3"/>';
 $('svg').innerHTML=`<defs><radialGradient id="vol" cx=".38" cy=".35" r=".75"><stop offset="0" stop-color="#f4f5f2"/><stop offset=".65" stop-color="#d3d6d3"/><stop offset="1" stop-color="#878e90"/></radialGradient><radialGradient id="lit" cx=".5" cy=".42" r=".65"><stop offset="0" stop-color="#fff"/><stop offset=".45" class="c"/><stop offset="1" class="c" stop-opacity=".75"/></radialGradient><radialGradient id="g"><stop offset="0" class="c"/><stop offset="1" class="c" stop-opacity="0"/></radialGradient></defs><ellipse id="halo" cx="150" cy="200" rx="190" ry="240" fill="url(#g)"/>${glass}${inner}${coat}${cap}`;
}
function mix(a,b,f){return'#'+[1,3,5].map(i=>{const u=parseInt(a.substr(i,2),16),v=parseInt(b.substr(i,2),16);return Math.round(u+(v-u)*f).toString(16).padStart(2,'0')}).join('')}
function kelvin(t){const P=[[2700,'#ffb46b'],[3000,'#ffc78a'],[4200,'#fff0dc'],[5000,'#fffaf4'],[6500,'#cfe0ff']];let i=0;while(i<3&&t>P[i+1][0])i++;return mix(P[i][1],P[i+1][1],(t-P[i][0])/(P[i+1][0]-P[i][0]))}
$('kel').oninput=e=>$('kv').textContent=e.target.value+' K';
function frame(now){
 const dt=Math.min((now-last)/1000,.1)*(paused?0:speed),L=T[k];last=now;
 if(on&&cool<=0){x=Math.min(1,x+dt/L.warm);time+=dt}
 else{cool=Math.max(0,cool-dt);if(!on)x=0}
 let j=0;while(j<L.s.length-2&&x>L.s[j+1][0])j++;
 const a=L.s[j],b=L.s[j+1],f=(x-a[0])/(b[0]-a[0]),col=mix(a[1],L.k&&j===L.s.length-2?kelvin(+$('kel').value):b[1],Math.min(f,1));
 let lum=on&&cool<=0?a[2]+(b[2]-a[2])*f:0;
 // crépitement de l'amorceur
 const starting=!paused&&on&&cool<=0&&time<3;
 if(starting&&Math.random()<.6)lum=Math.random()<.15?.5:0;
 const q=s=>$('svg').querySelectorAll(s);
 q('.c').forEach(e=>e.style.stopColor=col);
 $('halo').style.opacity=lum*.75;
 q('.arc').forEach(e=>{e.style.stroke=lum?col:'#39424f';e.style.opacity=lum?.45+.55*lum:1;e.style.filter=lum?`drop-shadow(0 0 ${4+22*lum}px ${col})`:'none'});
 q('.coat').forEach(e=>e.style.opacity=lum?.2+.8*lum:0);
 q('.halo2').forEach(e=>e.style.filter=lum?`drop-shadow(0 0 ${30*lum}px ${col})`:'none');
 $('phase').textContent=!on?(cool>0?`Éteinte, encore chaude (${Math.ceil(cool)} s)`:'Éteinte'):cool>0?`Réamorçage à chaud impossible, attendez ${Math.ceil(cool)} s`:starting?'Impulsions d’amorçage':(x>=1?b:a)[3];
 $('bar').value=x;
 $('t').textContent=`${Math.floor(time/60)} min ${String(Math.floor(time%60)).padStart(2,'0')} s`;
 $('flux').textContent=Math.round(lum*w*L.lm)+' lm';
 $('w').textContent=(on&&cool<=0?Math.round(w*(.5+.5*x)):0)+' W';
 $('pause').textContent=paused?'Reprendre':'Pause';
 $('go').textContent=on?'Éteindre':'Allumer';
 requestAnimationFrame(frame);
}
$('pause').onclick=()=>paused=!paused;
$('bar').oninput=e=>{on=true;cool=0;x=+e.target.value;time=Math.max(3,x*T[k].warm)};
$('go').onclick=()=>{paused=false;if(on){if(x>.2)cool=T[k].re*x;on=false}else{on=true;time=0;x=0}};
ui();requestAnimationFrame(frame);
</script>
</body>
</html>
