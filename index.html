<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>A birthday surprise for you</title>
<meta name="claude:search" content="A birthday surprise page with a cake. Tap the candles to blow them out, then confetti falls and a birthday message appears. Deep plum with pink and yellow.">
<link href="https://fonts.googleapis.com/css2?family=Young+Serif&family=Nunito:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#3b0f36;--ink:#fff3f7;--pink:#ff8fb3;--gold:#ffd56b;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:1.1rem/1.6 Nunito,sans-serif;text-align:center}
main{max-width:34rem;margin:auto;padding:3rem 1.25rem}
h1{font:400 clamp(2.2rem,9vw,3.6rem)/1.15 "Young Serif",serif;margin:0 0 1rem}
.cake{position:relative;width:14rem;margin:5rem auto 2rem}
.candles{position:absolute;bottom:100%;left:0;right:0;display:flex;justify-content:space-evenly}
.candle{width:10px;height:44px;background:var(--gold);border-radius:3px;position:relative}
.candle::after{content:"";position:absolute;bottom:48px;left:-4px;width:18px;height:26px;background:#ffb02e;border-radius:50% 50% 50% 50%/65% 65% 35% 35%;animation:f .5s infinite alternate}
.out .candle::after{display:none}
h2{font:400 1.7rem/1.3 "Young Serif",serif;margin:3.5rem 0 1rem}
.row{display:flex;flex-wrap:wrap;gap:.8rem;justify-content:center}
.balloon{width:5rem;height:6rem;padding:0;border-radius:50% 50% 48% 48%;background:var(--pink);font-size:1.6rem}
.gift{background:none;color:var(--ink);border:2px dashed var(--pink);border-radius:.8rem;flex:1 1 9rem}
#why,#won{min-height:3.5rem;color:var(--gold)}
#space{position:fixed;inset:0;z-index:5;background:#12062b;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2rem;animation:in 1.2s}
#space[hidden]{display:none}
#stars{position:absolute;inset:0;width:100%;height:100%}
#scene{position:relative;display:grid;place-items:center}
#tilt{transform:perspective(900px) rotateX(48deg) rotate(-8deg)}
#couple{position:absolute;width:62%;height:auto;overflow:visible}
#disk{position:relative;width:min(80vw,55vh);height:min(80vw,55vh);animation:spin 8s linear infinite}
#song{position:relative;background:var(--gold);color:#3b0f36;font-weight:700;border-radius:2rem;padding:.8rem 1.8rem;text-decoration:none}
#space p{position:relative;margin:0;font:400 1.6rem "Young Serif",serif}
main.pop{animation:pop .9s forwards}
@keyframes pop{40%{transform:scale(1.12)}to{transform:scale(0);opacity:0}}
@keyframes in{from{opacity:0}}
@keyframes spin{to{transform:rotate(360deg)}}
@media (prefers-reduced-motion:reduce){#disk{animation:none}}
#space{overflow:auto;justify-content:safe center;gap:.5rem!important;background:#0b0818!important}
#space>*{flex-shrink:0}
#code{position:relative;width:min(92vw,28rem);height:8em;margin:0;overflow:hidden;text-align:left;background:#15112b;color:#c9b6ff;border-radius:.6rem;padding:.8rem;font:.8rem/1.6 monospace}
@keyframes f{to{transform:scale(.85,1.1) rotate(5deg)}}
.top{height:3.5rem;background:var(--pink);border-radius:1rem 1rem 0 0;border-bottom:.8rem dotted var(--ink)}
.base{height:4.5rem;background:#c94f7c;border-radius:0 0 .5rem .5rem}
button{font:700 1.1rem Nunito,sans-serif;background:var(--gold);color:#3b0f36;border:0;border-radius:2rem;padding:.8rem 1.8rem;cursor:pointer}
button:focus-visible{outline:3px solid var(--ink);outline-offset:3px}
#letter{margin-top:2rem}
.bit{position:fixed;top:-20px;width:9px;height:15px;pointer-events:none;animation:d linear forwards}
@keyframes d{to{transform:translateY(110vh) rotate(720deg)}}
@media (prefers-reduced-motion:reduce){.candle::after{animation:none}.bit{display:none}}
</style>
</head>
<body>
<main>
<canvas id="bouquet" width="640" height="760" role="img" aria-label="A big bouquet of purple flowers made of code" style="width:100%;height:auto"></canvas>
<h1 id="title">Happy birthday, <bdi lang="ar">دوعتي</bdi></h1>
<p id="hint">Make a wish, then blow out your candles.</p>
<div class="cake" id="cake">
<div class="candles"><i class="candle"></i><i class="candle"></i><i class="candle"></i><i class="candle"></i><i class="candle"></i></div>
<div class="top"></div><div class="base"></div>
</div>
<button id="blow">Blow out the candles</button>
<section id="letter" hidden aria-live="polite">
<p id="message">You make every day brighter. I’m so lucky to have you in my life. I hope this year brings you everything you wished for just now. I love you.</p>
<p id="from">Forever yours ❤️</p>
<h2>Pop a balloon</h2>
<div class="row" id="balloons"></div>
<p id="why" aria-live="polite">Each one hides a reason I love you.</p>
<h2>Your birthday gifts</h2>
<div class="row">
<button class="gift">🎁 Gift 1</button><button class="gift">🎁 Gift 2</button><button class="gift">🎁 Gift 3</button>
</div>
<h2>One last question</h2>
<p>Do you love me?</p>
<div class="row"><button id="yes">Yes</button><button id="no">No</button></div>
<p id="won" aria-live="polite"></p>
</section>
</main>
<div id="space" hidden>
<canvas id="stars"></canvas>
<p>You are my universe, <bdi lang="ar">دوعتي</bdi></p>
<div id="scene"><canvas id="disk" width="600" height="600" hidden></canvas></div>
<button id="song">Pause music</button>
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const ctx=document.getElementById('bouquet').getContext('2d');
ctx.textAlign='center';ctx.textBaseline='middle';
const jobs=[];
function word(t,x,y,a,c,s){jobs.push(()=>{ctx.save();ctx.translate(x,y);ctx.rotate(a);ctx.fillStyle=c;ctx.font=`bold ${s}px monospace`;ctx.fillText(t,0,0);ctx.restore()})}
const heads=[[320,110],[210,140],[430,140],[125,225],[265,230],[385,225],[515,225],[190,320],[320,335],[450,320],[90,345],[550,345],[260,420],[385,420]];
heads.forEach(([x,y])=>{
  for(let i=1;i<=14;i++){const p=i/15;word('{ }',x+(320-x)*p,y+(640-y)*p,Math.atan2(640-y,320-x),'#7fd99a',15)}
});
['<leaf/>','</love>','<leaf/>','</love>'].forEach((t,i)=>{for(let k=0;k<4;k++)word(t,i<2?170+k*22:470-k*22,470+i%2*55+k*12,i<2?.5:-.5,'#5fc481',18)});
const purple=['#b77bff','#d6a8ff','#9d5cf0','#e9cfff'];
heads.forEach(([x,y],n)=>{
  [[52,12,'love()'],[32,9,'you;'],[15,6,'<3']].forEach(([r,count,t],ring)=>{
    for(let i=0;i<count;i++){const a=i/count*Math.PI*2+ring*.3+n;word(t,x+Math.cos(a)*r,y+Math.sin(a)*r,a,purple[(n+ring)%4],17)}
  });
  word('*',x,y,0,'#ffd56b',30);
});
['if(her){','  smile++;','}'].forEach((t,i)=>word(t,320,625+i*22,0,'#ff8fb3',22));
for(let i=0;i<5;i++){word('return love;',320,700+i*11,(i-2)*.08,'#d6a8ff',13)}
if(matchMedia('(prefers-reduced-motion:reduce)').matches)jobs.forEach(j=>j());
else{let n=0;const grow=()=>{for(let i=0;i<4&&n<jobs.length;i++)jobs[n++]();if(n<jobs.length)requestAnimationFrame(grow)};grow()}
const $=id=>document.getElementById(id);
['Your beautiful smile','The way you laugh','Your kind heart','How you care about me','You feel like home'].forEach(r=>{
  const x=document.createElement('button');x.className='balloon';x.textContent='🎈';x.setAttribute('aria-label','Pop balloon');
  x.onclick=()=>{$('why').textContent=r;x.textContent='💥';x.disabled=true};
  $('balloons').append(x);
});
const gifts=['A bouquet of your favorite flowers 💐','A love letter written by hand 💌','A big hug, any time you want 🤗'];
document.querySelectorAll('.gift').forEach((g,i)=>g.onclick=()=>g.textContent=gifts[i]);
let tries=0;
$('no').onclick=()=>{
  const t=['Are you sure?','Think again 🥺','Wrong button!'];
  $('won').textContent=t[Math.min(tries,2)];
  $('yes').style.transform=`scale(${1+ ++tries*.15})`;
  if(tries>2)$('no').hidden=true;
};
function couple(){
  const x2=$('disk').getContext('2d');x2.fillStyle='#14102a';x2.fillRect(0,0,600,600);
  x2.font='bold 11px monospace';x2.textAlign='center';
  const words=['love','you','night','stars','home','دوعتي','birthday','smile'];
  for(let r=30,k=0;r<298;r+=12){const n=Math.floor(r/7);for(let i=0;i<n;i++,k++){x2.save();x2.translate(300,300);x2.rotate(i/n*6.283);x2.fillStyle=['#5d4a8c','#8a6fc4','#46386b'][k%3];x2.fillText(words[k%8],0,-r);x2.restore()}}
  const W=Math.min(innerWidth*.98,innerHeight*.58),R=new THREE.WebGLRenderer({antialias:true,alpha:true});
  R.setPixelRatio(Math.min(devicePixelRatio,2));R.setSize(W,W);$('scene').append(R.domElement);
  const sc=new THREE.Scene(),cam=new THREE.PerspectiveCamera(42,1,.1,100),spin=new THREE.Group(),pair=new THREE.Group(),trees=new THREE.Group();
  cam.position.set(0,5.6,6.4);cam.lookAt(0,0,0);sc.add(spin,new THREE.HemisphereLight(0x8899ff,0x221133,.55));
  const mat=(c,glow)=>new THREE.MeshStandardMaterial({color:c,roughness:.7,emissive:glow?c:0});
  let cur=spin;
  const add=(g,m,x,y,z)=>{const o=new THREE.Mesh(g,m);o.position.set(x,y,z);cur.add(o);return o};
  const ball=(m,r,x,z,y=.3)=>add(new THREE.SphereGeometry(r,20,14),m,x,y,z);
  function limb(m,r,x1,z1,x2,z2){
    const dx=x2-x1,dz=z2-z1,o=add(new THREE.CylinderGeometry(r,r,Math.hypot(dx,dz),14),m,(x1+x2)/2,.3,(z1+z2)/2);
    o.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),new THREE.Vector3(dx,0,dz).normalize());
    ball(m,r,x1,z1);ball(m,r,x2,z2);
  }
  const top=mat(0xffffff);top.map=new THREE.CanvasTexture($('disk'));
  add(new THREE.CylinderGeometry(3,3,.2,72),[mat(0x7a3fd0),top,mat(0x14102a)],0,-.1,0);
  cur=pair;spin.add(pair);pair.scale.setScalar(.6);
  const skin=mat(0xd9a07c),hair=mat(0x2b1710),shirt=mat(0x3d6fb8),pants=mat(0x25304f),dress=mat(0xc94f9c);
  [[-.62,shirt,pants],[.62,dress,skin]].forEach(([x,body,legs],i)=>{
    const out=i?1:-1;
    ball(skin,.33,x,-1.35,.34);ball(hair,.34,x,-1.47,.24);
    limb(body,.31,x,-.8,x,.15);
    [-.17,.17].forEach(d=>{limb(legs,.14,x+d,.35,x+d*1.3,1.6);ball(hair,.17,x+d*1.3,1.75)});
    limb(body,.11,x+out*.36,-.75,x+out*.55,.15);
    limb(body,.11,x-out*.36,-.75,x-out*.62,.2);ball(skin,.13,x-out*.62,.3);
    if(i){ball(hair,.42,x+.1,-1.55,.18);const k=add(new THREE.CylinderGeometry(.28,.52,.9,24),dress,x,.28,.45);k.rotation.x=-Math.PI/2;k.scale.z=.6}
  });
  cur=trees;spin.add(trees);
  const green=mat(0x2f8f6a),lights=[mat(0xffd56b,1),mat(0xff8fb3,1),mat(0xb77bff,1)],petal=[mat(0x9d5cf0),mat(0xd6a8ff),mat(0x7a3fd0)];
  for(let n=0;n<16;n++){
    const a=n*.3927,d=n%2?2.65:2.15,x=Math.cos(a)*d,z=Math.sin(a)*d,h=.35+n%3*.25;
    add(new THREE.CylinderGeometry(.025,.035,h,6),green,x,h/2,z);
    for(let i=0;i<6;i++)ball(petal[n%3],.11,x+Math.cos(i*1.047)*.14,z+Math.sin(i*1.047)*.14,h);
    ball(lights[0],.08,x,z,h+.07);
  }
  cur=sc;
  const moon=new THREE.Shape();moon.absarc(0,0,.6,1.2,5.08,false);moon.quadraticCurveTo(-.55,0,.217,.56);
  add(new THREE.ExtrudeGeometry(moon,{depth:.15,bevelEnabled:false}),mat(0xffe9a8,1),-2.6,2,-2.5);
  const heart=new THREE.Shape();heart.moveTo(0,-.3);heart.bezierCurveTo(-.6,.1,-.25,.5,0,.2);heart.bezierCurveTo(.25,.5,.6,.1,0,-.3);
  const hg=new THREE.ExtrudeGeometry(heart,{depth:.1,bevelEnabled:false});
  [[2.7,1.8,-2],[1.8,2.6,-2.5],[3,2.9,-1.5]].forEach(h=>add(hg,lights[1],...h));
  const glow=new THREE.PointLight(0xc99bff,1.2,9);glow.position.set(0,2.5,0);sc.add(glow);
  const pts=new Float32Array(900).map((_,i)=>i%3==1?Math.random()*5:Math.random()*8-4),sg=new THREE.BufferGeometry();
  sg.setAttribute('position',new THREE.BufferAttribute(pts,3));
  sc.add(new THREE.Points(sg,new THREE.PointsMaterial({color:0xffffff,size:.035})));
  const code=['world = Island(words=love)','flowers.bloom()       # for you','moon.shine()          # all night','us = Couple("دوعتي", "me")','us.lie_down(under=stars)','while True:','    spin(world)','    love(you)         # forever'];
  const pre=document.createElement('pre');pre.id='code';pre.dir='ltr';$('scene').after(pre);
  let n=0,c=0;const text=code.join('\n');(function type(){pre.textContent=text.slice(0,c++).split('\n').slice(-5).join('\n');if(c<=text.length)setTimeout(type,70)})();
  const still=matchMedia('(prefers-reduced-motion:reduce)').matches,t0=performance.now();
  const grow=(t,at)=>still?1:Math.max(.001,Math.min(1,(t-at)/1.5));
  (function loop(){
    const t=(performance.now()-t0)/1000;
    trees.scale.set(1,grow(t,3),1);pair.visible=still||t>6;
    if(!still){spin.rotation.y=-t*.3;for(let i=1;i<900;i+=3){pts[i]-=.008;if(pts[i]<0)pts[i]=5}sg.attributes.position.needsUpdate=true}
    R.render(sc,cam);requestAnimationFrame(loop);
  })();
}
function universe(){
  document.querySelector('main').hidden=true;$('space').hidden=false;
  const s=$('stars'),w=s.width=innerWidth,h=s.height=innerHeight,g=s.getContext('2d'),words=['*','.','love()','<3','{ }','you;','01'];
  g.fillStyle='#08070f';g.fillRect(0,0,w,h);g.font='10px monospace';
  const wall=['love','quiet','night','stars','home','دوعتي','you','dream','{ }','<3','01'],pick=()=>wall[Math.random()*wall.length|0];
  for(let y=8;y<h;y+=11){g.fillStyle='#8c86b8';for(let x=0;x<w;x+=34){g.globalAlpha=Math.random()<.03?.6:.13;g.fillText(pick(),x,y)}}
  for(let x=6;x<w;x+=13){g.save();g.translate(x,0);g.rotate(Math.PI/2);g.globalAlpha=.18+Math.random()*.25;g.fillStyle=['#6f68a0','#a79bd6','#4d4778'][x%3];let t='';for(let i=0;i<9;i++)t+=pick()+' ';g.fillText(t,0,0,h*.2);g.restore()}
  const lamp=g.createRadialGradient(w/2,h*.4,0,w/2,h*.4,Math.max(w,h)*.55);lamp.addColorStop(0,'rgba(150,100,220,.25)');lamp.addColorStop(.6,'rgba(0,0,0,0)');lamp.addColorStop(1,'rgba(0,0,0,.6)');g.globalAlpha=1;g.fillStyle=lamp;g.fillRect(0,0,w,h);
  const d=$('disk').getContext('2d');d.textAlign='center';d.textBaseline='middle';
  for(let r=80;r<=285;r+=19){const n=Math.floor(r/9);for(let i=0;i<n;i++){d.save();d.translate(300,300);d.rotate(i/n*Math.PI*2);d.fillStyle=['#b77bff','#d6a8ff','#8a4be0'][(r+i)%3];d.font='bold 14px monospace';d.fillText(i%2?'love();':'her++;',0,-r);d.restore()}}
  try{couple()}catch(e){$('disk').hidden=false}
}
let ac,step=0;
function tone(f,t,len,vol,type){const o=ac.createOscillator(),g=ac.createGain();o.type=type;o.frequency.value=f;g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+len*.3);g.gain.linearRampToValueAtTime(0,t+len);o.connect(g).connect(ac.destination);o.start(t);o.stop(t+len)}
function music(){
  try{ac=new AudioContext()}catch(e){return}
  const chords=[[130.8,196,329.6],[110,164.8,261.6],[87.3,174.6,261.6],[98,196,293.7]];
  const play=()=>{if(ac.state!=='running')return;const c=chords[step++%4],t=ac.currentTime+.05;c.forEach(f=>tone(f,t,9.5,.03,'sine'));[2,5].forEach((at,i)=>tone(c[2-i]*2,t+at,3.5,.015,'sine'))};
  ac.resume().then(play);setInterval(play,8000);
}
$('song').onclick=()=>{if(!ac)return;const on=ac.state==='running';on?ac.suspend():ac.resume();$('song').textContent=on?'Play music':'Pause music'};
$('yes').onclick=()=>{
  music();
  $('won').textContent='I love you more ❤️';$('yes').disabled=true;
  setTimeout(()=>{document.querySelector('main').classList.add('pop');setTimeout(universe,900)},1500);
};
const b=$('blow');
b.onclick=()=>{
  document.getElementById('cake').classList.add('out');
  document.getElementById('letter').hidden=false;
  document.getElementById('hint').textContent='Your wish is on its way ✨';
  b.hidden=true;
  for(let i=0;i<90;i++){
    const c=document.createElement('i');c.className='bit';
    c.style.cssText=`left:${Math.random()*100}vw;background:${['#ff8fb3','#ffd56b','#8fe3d0','#fff'][i%4]};animation-duration:${2+Math.random()*3}s;animation-delay:${Math.random()}s`;
    c.onanimationend=()=>c.remove();document.body.append(c);
  }
};
</script>
</body>
</html>
