# Fuga-dos-caraguejo-
<!doctype html>
<html lang="pt-BR"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>A Ilha do Farol Apagado</title>
<meta name="claude:search" content="Jogo de aventura 3D de mundo aberto em terceira pessoa. O jogador explora uma ilha, coleta cristais, foge de caranguejos e reacende um farol. Visual low poly.">
<style>
:root{color-scheme:light dark;--p:#08202b;--t:#fff}
@media(prefers-color-scheme:dark){:root{--p:#04141c;--t:#eef}}
html,body{margin:0;height:100%;overflow:hidden;background:var(--p);color:var(--t);font:16px system-ui,sans-serif;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{display:block}
#h,#m{position:fixed;left:12px;right:12px;background:var(--p);color:var(--t);border-radius:10px;padding:8px 12px;text-align:center}
#h{top:0;margin-top:calc(env(safe-area-inset-top,0px) + 8px)}
#m{top:30%;display:none}
button{font:inherit;font-weight:700;border:0;border-radius:99px;padding:14px 20px;background:#ffc65c;color:#08202b}
#at{position:fixed;right:18px;bottom:0;margin-bottom:calc(env(safe-area-inset-bottom,0px) + 92px);touch-action:none}
#es{position:fixed;right:18px;bottom:0;margin-bottom:160px;touch-action:none}
#mp{position:fixed;left:12px;top:56px;width:110px;height:110px;pointer-events:none}
#j{position:fixed;right:18px;bottom:0;margin-bottom:calc(env(safe-area-inset-bottom,0px) + 24px);touch-action:none}
</style></head><body>
<div id="h">Carregando…</div>
<div id="m"><p id="mt"></p><button id="r">Jogar de novo</button></div>
<button id="j">Pular</button><button id="at">Atacar</button><button id="es">Esquivar</button><canvas id="mp" width="120" height="120"></canvas>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const T=THREE,sc=new T.Scene(),cam=new T.PerspectiveCamera(65,1,.1,900),rd=new T.WebGLRenderer({antialias:true});
document.body.prepend(rd.domElement);
sc.fog=new T.Fog(0xf2b98a,80,340);rd.shadowMap.enabled=true;rd.shadowMap.type=T.PCFSoftShadowMap;
const ceu=new T.Mesh(new T.SphereGeometry(600,24,16),new T.ShaderMaterial({side:T.BackSide,depthWrite:false,vertexShader:'varying vec3 v;void main(){v=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);}',fragmentShader:'varying vec3 v;void main(){vec3 d=normalize(v);float a=max(d.y,0.);vec3 c=mix(vec3(.95,.72,.54),vec3(.45,.62,.82),smoothstep(0.,.2,a));c=mix(c,vec3(.13,.24,.48),smoothstep(.2,.8,a));float s=max(dot(d,normalize(vec3(.5,.25,-.8))),0.);c+=vec3(1.,.75,.4)*(pow(s,900.)+pow(s,12.)*.35);gl_FragColor=vec4(c,1.);}'}));sc.add(ceu);
const nuvens=new T.Group();sc.add(nuvens);const ng=new T.SphereGeometry(1,8,6),nm=new T.MeshBasicMaterial({color:0xffe3d0,transparent:true,opacity:.75,fog:false});
for(let i=0;i<60;i++){const q=Math.floor(i/5),a=q*2.4,o=new T.Mesh(ng,nm);o.position.set(Math.cos(a)*(180+q*12)+(i%5)*11,85+q%4*12+(i%2)*3,Math.sin(a)*(180+q*12));o.scale.set(15,5+i%3*2,10);nuvens.add(o)}
sc.add(new T.HemisphereLight(0xbcd8ff,0x4a3d2a,.65));
const sol=new T.DirectionalLight(0xffc98a,.95);sol.castShadow=true;sol.shadow.mapSize.set(2048,2048);sol.shadow.bias=-.001;Object.assign(sol.shadow.camera,{left:-60,right:60,top:60,bottom:-60,far:250});sc.add(sol,sol.target);
let larg,alt,girado;
function size(){girado=innerHeight>innerWidth;larg=girado?innerHeight:innerWidth;alt=girado?innerWidth:innerHeight;
 Object.assign(document.body.style,{position:'fixed',width:larg+'px',height:alt+'px',top:'0',left:girado?innerWidth+'px':'0',transformOrigin:'0 0',transform:girado?'rotate(90deg)':'none'});
 rd.setPixelRatio(Math.min(devicePixelRatio,2));rd.setSize(larg,alt);cam.aspect=larg/alt;cam.updateProjectionMatrix()}
onresize=size;size();
const H=(x,z)=>{const d=Math.hypot(x,z)/200;return (1-d*d)*8+Math.sin(x*.05)*Math.cos(z*.06)*7*Math.max(0,1-d)+Math.sin((x+z)*.11)*1.2-2};
const mat=c=>new T.MeshLambertMaterial({color:c,flatShading:true});
function mesh(g,c,x=0,y=0,z=0,pai=sc){const m=new T.Mesh(g,mat(c));m.position.set(x,y,z);m.castShadow=m.receiveShadow=true;pai.add(m);return m}
const g=new T.PlaneGeometry(460,460,110,110);g.rotateX(-Math.PI/2);
const p=g.attributes.position,cores=[];
for(let i=0;i<p.count;i++){const y=H(p.getX(i),p.getZ(i));p.setY(i,y);const x=p.getX(i),z=p.getZ(i),c=new T.Color(0xe3cb8f).lerp(new T.Color(0x5c9a3e),T.MathUtils.smoothstep(y,.8,2.5));c.lerp(new T.Color(0x2f6a35),(Math.sin(x*.13)*Math.sin(z*.11)+1)*.3).lerp(new T.Color(0x8a8578),T.MathUtils.smoothstep(y,7,10));c.offsetHSL(0,0,Math.sin(i*12.9)*.025);cores.push(c.r,c.g,c.b)}
g.setAttribute('color',new T.Float32BufferAttribute(cores,3));g.computeVertexNormals();
const chao=new T.Mesh(g,new T.MeshLambertMaterial({vertexColors:true}));chao.receiveShadow=true;sc.add(chao);
const ag=new T.PlaneGeometry(1200,1200,120,120);ag.rotateX(-Math.PI/2);const ap=ag.attributes.position;
const mar=new T.Mesh(ag,new T.MeshPhongMaterial({color:0x1d7f96,specular:0xffb070,shininess:60,flatShading:true,transparent:true,opacity:.86}));sc.add(mar);
const tg=new T.CylinderGeometry(.4,.6,4,5),fg=new T.ConeGeometry(2.4,5,6),rg=new T.DodecahedronGeometry(1.4);
for(let i=0;i<500;i++){const a=i*2.399,r=Math.sqrt(i/500)*185,x=Math.cos(a)*r+Math.sin(i*7)*6,z=Math.sin(a)*r,y=H(x,z);
 if(y<1.5||Math.hypot(x,z+90)<14||Math.hypot(x,z-120)<10)continue;
 if(i%6){mesh(tg,0x6b4a2f,x,y+2,z);mesh(fg,i%2?0x2f6b3a:0x3d7d3f,x,y+5.5,z);mesh(fg,i%2?0x4a8c44:0x5a9a48,x,y+8,z).scale.setScalar(.7)}else mesh(rg,0x8b8f8a,x,y+.5,z)}
const fy=H(0,-90);
mesh(new T.CylinderGeometry(3,4.5,24,10),0xf2eee6,0,fy+12,-90);
mesh(new T.CylinderGeometry(3.6,3.6,5,10),0xc0392b,0,fy+10,-90);
const lamp=mesh(new T.SphereGeometry(2.8,10,8),0x333333,0,fy+26,-90);
mesh(new T.ConeGeometry(4,3,10),0xc0392b,0,fy+30,-90);
const eu=new T.Group();sc.add(eu);
mesh(new T.BoxGeometry(1.2,1.5,.8),0xe0672f,0,1.6,0,eu);
mesh(new T.SphereGeometry(.55,8,6),0xf0c49a,0,2.9,0,eu);
mesh(new T.ConeGeometry(.9,.6,8),0x4a3020,0,3.45,0,eu);
const pernas=[-.35,.35].map(x=>mesh(new T.BoxGeometry(.4,.9,.5),0x26384a,x,.45,0,eu));
const bracos=[-.85,.85].map(x=>{const b=new T.Group();b.position.set(x,2.25,0);eu.add(b);mesh(new T.BoxGeometry(.35,1.1,.4),0xe0672f,0,-.45,0,b);mesh(new T.SphereGeometry(.25,6,5),0xf0c49a,0,-1.15,0,b);return b});
mesh(new T.BoxGeometry(.16,.12,2.2),0xdde6ee,0,-1.15,1.3,bracos[0]);mesh(new T.BoxGeometry(.7,.18,.18),0xffc65c,0,-1.15,.35,bracos[0]);
const tufo=new T.InstancedMesh(new T.ConeGeometry(.25,1.1,3),mat(0x6fae45),2500),flor=new T.InstancedMesh(new T.SphereGeometry(.22,5,4),mat(0xffd45c),400),d0=new T.Object3D();
for(const[im,N]of[[tufo,2500],[flor,400]]){for(let i=0;i<N;i++){const a=i*2.399+N,r=Math.sqrt(i/N)*170,x=Math.cos(a)*r+Math.sin(i)*4,z=Math.sin(a)*r,y=H(x,z);d0.position.set(x,y>1.8?y+.4:-20,z);d0.updateMatrix();im.setMatrixAt(i,d0.matrix)}sc.add(im)}
const cris=[[60,100],[-90,60],[110,-20],[-120,-50],[40,-140],[0,20]].map(([x,z])=>{
 const m=mesh(new T.OctahedronGeometry(1.3),0x5ff5ff,x,H(x,z)+2.5,z);m.material.emissive.set(0x1c8a99);
 mesh(new T.CylinderGeometry(.15,.15,30,4),0xaaffff,x,H(x,z)+18,z,sc).userData.c=m;m.userData.feixe=sc.children[sc.children.length-1];return m});
const bichos=[[30,60],[-60,40],[80,-40],[-100,-20],[20,-110],[50,30],[-30,-60],[-70,100],[25,95],[-25,75],[90,40],[-90,-70],[55,-90],[-50,-110],[0,-40],[75,80],[0,-74]].map(([x,z])=>{
 const b=new T.Group();sc.add(b);mesh(new T.SphereGeometry(1.2,8,6),0xd63a2f,0,.8,0,b).scale.y=.6;
 for(const s of[-1,1]){mesh(new T.SphereGeometry(.5,6,5),0xd63a2f,s*1.4,1,.8,b);mesh(new T.SphereGeometry(.2,6,5),0x111111,s*.35,1.6,.6,b)}
 b.userData={x,z};return b});
const bola=mesh(new T.SphereGeometry(1,10,8),0x9fe8ff);bola.material.emissive.set(0x2a7fa0);bola.visible=false;const dir=new T.Vector3();let espera=2;
eu.traverse(o=>o.receiveShadow=false);
let vida,n,yaw,vy,inv,fim,golpe,tempo,pos=new T.Vector3();
const chefe=bichos[bichos.length-1];chefe.scale.setScalar(3.5);
const raio=b=>1.6*b.scale.x+1;
function atacar(){if(fim||golpe>0)return;golpe=.4;som(180);for(const b of bichos){const dx=b.position.x-pos.x,dz=b.position.z-pos.z,d=Math.hypot(dx,dz)||1;if(!b.visible||d>raio(b)+3)continue;eu.rotation.y=Math.atan2(dx,dz);const u=b.userData,f=b==chefe?1:5;b.position.x+=dx/d*f;b.position.z+=dz/d*f;if(--u.hp<=0){b.visible=false;u.t=12;explode(b.position,0xff6a4a)}}}
at.onpointerdown=atacar;
function reset(){vida=3;n=0;yaw=0;vy=0;inv=2;fim=false;pos.set(0,H(0,120),120);
 cris.forEach(c=>c.visible=c.userData.feixe.visible=true);
 golpe=0;tempo=180;bola.visible=false;espera=2;bichos.forEach(b=>{b.position.set(b.userData.x,0,b.userData.z);b.userData.hp=b==chefe?10:2;b.visible=b!=chefe});
 lamp.material.color.set(0x333333);lamp.material.emissive.set(0);m.style.display='none'}
function acabar(txt){fim=true;mt.textContent=txt;m.style.display='block'}
const k={},toque={};
onkeydown=e=>{k[e.code]=1;if(e.code=='Space')pular();if(e.code=='KeyF'&&!e.repeat)atacar()};onkeyup=e=>k[e.code]=0;
function pular(){if(pos.y<=H(pos.x,pos.z)+.05)vy=11}
j.onpointerdown=pular;r.onclick=reset;
const tela=rd.domElement;
const xy=e=>girado?[e.clientY,innerWidth-e.clientX]:[e.clientX,e.clientY];
tela.onpointerdown=e=>{tela.setPointerCapture(e.pointerId);const[x,y]=xy(e);toque[e.pointerId]={x,y,ux:x,dx:0,dy:0,anda:e.pointerType!='mouse'&&x<larg/2}};
tela.onpointermove=e=>{const t=toque[e.pointerId];if(!t)return;const[x,y]=xy(e);
 if(t.anda){t.dx=Math.max(-1,Math.min(1,(x-t.x)/50));t.dy=Math.max(-1,Math.min(1,(y-t.y)/50))}
 else{yaw-=(x-t.ux)*.008;t.ux=x}};
let ac,esq=0,recarga=0,uv=3,un=0;const parts=[];
function som(f,d=.12,tipo='square'){try{ac=ac||new AudioContext();ac.resume();const o=ac.createOscillator(),v=ac.createGain();o.type=tipo;o.frequency.value=f;v.gain.setValueAtTime(.08,ac.currentTime);v.gain.exponentialRampToValueAtTime(.001,ac.currentTime+d);o.connect(v).connect(ac.destination);o.start();o.stop(ac.currentTime+d)}catch(e){}}
const pg=new T.BoxGeometry(.35,.35,.35);
function explode(p,c){for(let i=0;i<14;i++){const q=mesh(pg,c,p.x,p.y+1,p.z);q.userData={v:new T.Vector3(Math.random()*12-6,Math.random()*10+3,Math.random()*12-6),t:.7};parts.push(q)}}
function esquivar(){if(fim||performance.now()<recarga)return;recarga=performance.now()+1200;esq=.22;inv=Math.max(inv,.4);som(420,.15,'triangle')}
es.onpointerdown=esquivar;addEventListener('keydown',e=>{if(e.key=='Shift')esquivar()});
const mc=mp.getContext('2d');
function mapa(){mc.clearRect(0,0,120,120);mc.fillStyle='rgba(8,32,43,.75)';mc.beginPath();mc.arc(60,60,60,0,7);mc.fill();
 const pt=(x,z,c,r=3)=>{mc.fillStyle=c;mc.beginPath();mc.arc(60+x*.3,60+z*.3,r,0,7);mc.fill()};
 cris.forEach(q=>q.visible&&pt(q.position.x,q.position.z,'#5ff5ff',4));bichos.forEach(b=>b.visible&&pt(b.position.x,b.position.z,'#ff5040',b==chefe?6:2.5));pt(0,-90,'#ffc65c',5);pt(pos.x,pos.z,'#fff',4)}
tela.onpointerup=tela.onpointercancel=e=>delete toque[e.pointerId];
reset();
let antes=performance.now();
rd.setAnimationLoop(agora=>{
 const dt=Math.min(.05,(agora-antes)/1000);antes=agora;
 let f=(k.KeyW||k.ArrowUp?1:0)-(k.KeyS||k.ArrowDown?1:0),l=(k.KeyD?1:0)-(k.KeyA?1:0);
 for(const t of Object.values(toque))if(t.anda){f-=t.dy;l+=t.dx}
 yaw+=((k.ArrowLeft?1:0)-(k.ArrowRight?1:0))*dt*2.2;
 if(!fim){
  if((esq-=dt)>0&&!f&&!l)f=1;const vm=esq>0?48:16;
  const s=Math.sin(yaw),c=Math.cos(yaw),len=Math.max(1,Math.hypot(f,l)),vx=(-s*f+c*l)/len*vm*dt,vz=(-c*f-s*l)/len*vm*dt;
  if(H(pos.x+vx,pos.z+vz)>-.5&&Math.hypot(pos.x+vx,pos.z+vz+90)>5){pos.x+=vx;pos.z+=vz}
  if(f||l){eu.rotation.y=Math.atan2(vx,vz);pernas.forEach((q,i)=>q.rotation.x=Math.sin(agora/90+i*Math.PI)*.7)}else pernas.forEach(q=>q.rotation.x=0);
  vy-=28*dt;pos.y=Math.max(H(pos.x,pos.z),pos.y+vy*dt);if(pos.y==H(pos.x,pos.z))vy=0;
  inv-=dt;
  tempo-=dt;golpe-=dt;if(tempo<=0)acabar('A noite caiu antes de o farol acender.');
  if(n==6&&chefe.userData.hp>0)chefe.visible=true;
  for(const b of bichos){const u=b.userData;
   if(!b.visible){if(b!=chefe&&(u.t-=dt)<0){b.visible=true;u.hp=2;b.position.set(u.x,0,u.z)}continue}
   const dx=pos.x-b.position.x,dz=pos.z-b.position.z,d=Math.hypot(dx,dz),vel=b==chefe?10:10.5+n*.8;
   if(d<45&&d>raio(b)*.6&&inv<.8){b.position.x+=dx/d*vel*dt;b.position.z+=dz/d*vel*dt;b.rotation.y=Math.atan2(dx,dz)}
   b.position.y=H(b.position.x,b.position.z)+Math.abs(Math.sin(agora/110))*.25;
   if(d<raio(b)&&pos.y-b.position.y<b.scale.x*1.8&&inv<0){vida-=b==chefe?2:1;inv=1.6;if(vida<=0)acabar('Os caranguejos venceram.')}}
  eu.visible=true;h.style.background=inv>1?'#a01818':'';
  bracos.forEach((q,i)=>q.rotation.x=f||l?Math.sin(agora/90+(1-i)*Math.PI)*.6:0);if(golpe>0)bracos[0].rotation.x=-2.6+(.4-golpe)*7;
  for(const q of cris){q.rotation.y+=dt*2;if(q.visible&&pos.distanceTo(q.position)<4){q.visible=q.userData.feixe.visible=false;n++;vida=Math.min(3,vida+1);tempo+=10}}
  if(chefe.visible&&(espera-=dt)<0){espera=1.4+chefe.userData.hp*.1;bola.position.copy(chefe.position).y+=4;dir.copy(pos);dir.y+=1.5;dir.sub(bola.position).normalize();bola.visible=true}
  if(bola.visible){bola.position.addScaledVector(dir,26*dt);const alvo=Math.hypot(bola.position.x-pos.x,bola.position.y-pos.y-1.8,bola.position.z-pos.z);if(alvo<2&&inv<0){vida--;inv=1.6;bola.visible=false;if(vida<=0)acabar('As bolhas do chefe te venceram.')}if(bola.position.y<H(bola.position.x,bola.position.z))bola.visible=false}
  sol.intensity=.3+.65*Math.min(1,tempo/180);sc.fog.color.setHex(0x2a3354).lerp(new T.Color(0xf2b98a),Math.min(1,tempo/120));
  if(n==6&&chefe.userData.hp<=0&&Math.hypot(pos.x,pos.z+90)<9){lamp.material.color.set(0xffe27a);lamp.material.emissive.set(0xffb020);acabar('Farol aceso! Você salvou a ilha.')}
  const dist=Math.round(Math.hypot(pos.x,pos.z+90));
  h.textContent=`Vida ${Math.max(0,vida)}/3 · Cristais ${n}/6 · ${Math.ceil(tempo)}s · ${n<6?'Siga os feixes':chefe.userData.hp>0?'Chefe no farol! Golpes: '+chefe.userData.hp:'Vá ao farol: '+dist+' m'}`;
 }
 if(vida<uv)som(80,.3,'sawtooth');if(n>un){som(880,.35,'sine');explode(pos,0x5ff5ff)}uv=vida;un=n;
 for(let i=parts.length-1;i>=0;i--){const q=parts[i],u=q.userData;u.v.y-=25*dt;q.position.addScaledVector(u.v,dt);if((u.t-=dt)<0){sc.remove(q);q.material.dispose();parts.splice(i,1)}}
 mapa();
 eu.position.copy(pos);
 for(let i=0;i<ap.count;i++)ap.setY(i,Math.sin(ap.getX(i)*.12+agora*.0015)*.3+Math.cos(ap.getZ(i)*.15+agora*.0012)*.3);ap.needsUpdate=true;
 sol.position.set(pos.x+50,pos.y+45,pos.z-80);sol.target.position.copy(pos);nuvens.rotation.y=agora*.000008;
 const cx=pos.x+Math.sin(yaw)*13,cz=pos.z+Math.cos(yaw)*13;
 cam.position.set(cx,Math.max(pos.y+7,H(cx,cz)+3),cz);cam.lookAt(pos.x,pos.y+2.5,pos.z);
 rd.render(sc,cam);
});
</script></body></html>
