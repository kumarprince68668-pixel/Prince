<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>फाइटर जेट गेम</title>
<style>
body{margin:0;background:#111;display:flex;justify-content:center;align-items:center;min-height:100vh;}
#gameWrap{position:relative;width:100%;max-width:380px;margin:0 auto;font-family:sans-serif;}
#gc{display:block;width:100%;height:auto;background:#4a7fb5;border-radius:12px;touch-action:none;}
.hud{position:absolute;top:8px;left:8px;right:8px;display:flex;justify-content:space-between;color:#fff;font-size:13px;font-weight:500;text-shadow:0 1px 2px rgba(0,0,0,0.6);pointer-events:none;}
.btn-row{position:absolute;bottom:10px;left:0;right:0;display:flex;justify-content:space-between;padding:0 10px;pointer-events:none;}
.tbtn{pointer-events:auto;width:50px;height:50px;border-radius:50%;background:rgba(255,255,255,0.25);border:1px solid rgba(255,255,255,0.5);color:#fff;font-size:20px;display:flex;align-items:center;justify-content:center;user-select:none;}
.tbtn:active{background:rgba(255,255,255,0.45);}
.dpad{display:grid;grid-template-columns:repeat(3,36px);grid-template-rows:repeat(2,36px);gap:3px;pointer-events:auto;}
.dpad .tbtn{width:36px;height:36px;font-size:16px;border-radius:8px;}
#overlay{position:absolute;inset:0;display:none;flex-direction:column;align-items:center;justify-content:center;background:rgba(10,15,25,0.72);border-radius:12px;color:#fff;text-align:center;}
#overlay button{margin-top:12px;background:#fff;color:#0c447c;border:none;padding:10px 22px;border-radius:8px;font-size:15px;font-weight:500;}
</style>
</head>
<body>
<div id="gameWrap">
<canvas id="gc" width="380" height="520"></canvas>
<div class="hud">
<span id="scoreLbl">स्कोर: 0</span>
<span id="livesLbl">जान: 3</span>
</div>
<div class="btn-row">
<div class="dpad">
<div></div><div class="tbtn" id="bUp">&#8593;</div><div></div>
<div class="tbtn" id="bLeft">&#8592;</div><div class="tbtn" id="bDown">&#8595;</div><div class="tbtn" id="bRight">&#8594;</div>
</div>
<div class="tbtn" id="bFire" style="align-self:flex-end;">&#9679;</div>
</div>
<div id="overlay">
<div style="font-size:18px;font-weight:500;">गेम ओवर</div>
<div id="finalScore" style="font-size:14px;margin-top:4px;color:#ddd;"></div>
<button id="restartBtn">फिर से खेलो</button>
</div>
</div>
<script>
(function(){
const cv=document.getElementById('gc'),ctx=cv.getContext('2d');
const W=380,H=520;
let keys={};
let player,bullets,enemies,eBullets,particles,clouds,smokeTrail;
let score,lives,frame,spawnTimer,gameOver,diffLevel;

function reset(){
player={x:W/2,y:H-90,w:34,h:40,speed:3.6,cooldown:0,flicker:0};
bullets=[];enemies=[];eBullets=[];particles=[];smokeTrail=[];
clouds=[];
for(let i=0;i<8;i++)clouds.push({x:Math.random()*W,y:Math.random()*H,s:20+Math.random()*30,sp:0.3+Math.random()*0.6});
score=0;lives=3;frame=0;spawnTimer=0;gameOver=false;diffLevel=1;
document.getElementById('overlay').style.display='none';
updateHud();
}

function updateHud(){
document.getElementById('scoreLbl').textContent='स्कोर: '+score;
document.getElementById('livesLbl').textContent='जान: '+lives;
}

function drawPlayerJet(p){
ctx.save();
ctx.translate(p.x,p.y);
ctx.fillStyle='rgba(0,0,0,0.25)';
ctx.beginPath();ctx.ellipse(4,p.h/2+6,14,5,0,0,Math.PI*2);ctx.fill();
p.flicker+=0.3;
const flameLen=10+Math.sin(p.flicker)*4+Math.random()*3;
let grad=ctx.createLinearGradient(0,p.h/2,0,p.h/2+flameLen);
grad.addColorStop(0,'#fff4c2');grad.addColorStop(0.4,'#ff9d2e');grad.addColorStop(1,'rgba(255,60,20,0)');
ctx.fillStyle=grad;
ctx.beginPath();
ctx.moveTo(-5,p.h/2-2);ctx.lineTo(0,p.h/2+flameLen);ctx.lineTo(5,p.h/2-2);
ctx.closePath();ctx.fill();
ctx.fillStyle='#8d9499';
ctx.beginPath();
ctx.moveTo(0,-p.h/2);
ctx.lineTo(6,-6);
ctx.lineTo(5,p.h/2-4);
ctx.lineTo(0,p.h/2);
ctx.lineTo(-5,p.h/2-4);
ctx.lineTo(-6,-6);
ctx.closePath();ctx.fill();
ctx.fillStyle='#6b7277';
ctx.beginPath();
ctx.moveTo(-6,-2);ctx.lineTo(-20,10);ctx.lineTo(-16,14);ctx.lineTo(-4,6);ctx.closePath();ctx.fill();
ctx.beginPath();
ctx.moveTo(6,-2);ctx.lineTo(20,10);ctx.lineTo(16,14);ctx.lineTo(4,6);ctx.closePath();ctx.fill();
ctx.fillStyle='#53585c';
ctx.beginPath();ctx.moveTo(-4,p.h/2-10);ctx.lineTo(-11,p.h/2+2);ctx.lineTo(-3,p.h/2-2);ctx.closePath();ctx.fill();
ctx.beginPath();ctx.moveTo(4,p.h/2-10);ctx.lineTo(11,p.h/2+2);ctx.lineTo(3,p.h/2-2);ctx.closePath();ctx.fill();
let cg=ctx.createLinearGradient(0,-p.h/2+4,0,-2);
cg.addColorStop(0,'#bfe3ff');cg.addColorStop(1,'#4d8fc9');
ctx.fillStyle=cg;
ctx.beginPath();ctx.ellipse(0,-p.h/2+10,3.2,7,0,0,Math.PI*2);ctx.fill();
ctx.fillStyle='rgba(255,255,255,0.65)';
ctx.beginPath();ctx.ellipse(-1,-p.h/2+7,1,3,0.3,0,Math.PI*2);ctx.fill();
ctx.restore();
}

function drawEnemyJet(e){
ctx.save();
ctx.translate(e.x,e.y);
ctx.fillStyle='rgba(0,0,0,0.25)';
ctx.beginPath();ctx.ellipse(4,-e.h/2-6,13,4.5,0,0,Math.PI*2);ctx.fill();
ctx.fillStyle='#5a4536';
ctx.beginPath();
ctx.moveTo(0,e.h/2);
ctx.lineTo(5,5);
ctx.lineTo(4.5,-e.h/2+4);
ctx.lineTo(0,-e.h/2);
ctx.lineTo(-4.5,-e.h/2+4);
ctx.lineTo(-5,5);
ctx.closePath();ctx.fill();
ctx.fillStyle='#45362a';
ctx.beginPath();
ctx.moveTo(-5,2);ctx.lineTo(-19,-8);ctx.lineTo(-15,-11);ctx.lineTo(-4,-4);ctx.closePath();ctx.fill();
ctx.beginPath();
ctx.moveTo(5,2);ctx.lineTo(19,-8);ctx.lineTo(15,-11);ctx.lineTo(4,-4);ctx.closePath();ctx.fill();
ctx.fillStyle='#3a2c21';
ctx.beginPath();ctx.moveTo(-3,e.h/2-8);ctx.lineTo(-9,e.h/2+1);ctx.lineTo(-2,e.h/2-2);ctx.closePath();ctx.fill();
ctx.beginPath();ctx.moveTo(3,e.h/2-8);ctx.lineTo(9,e.h/2+1);ctx.lineTo(2,e.h/2-2);ctx.closePath();ctx.fill();
ctx.fillStyle='#2b6e4f';
ctx.beginPath();ctx.ellipse(-10,-2,2.5,4,0.4,0,Math.PI*2);ctx.fill();
ctx.beginPath();ctx.ellipse(10,-2,2.5,4,-0.4,0,Math.PI*2);ctx.fill();
let cg=ctx.createLinearGradient(0,e.h/2-10,0,e.h/2-2);
cg.addColorStop(0,'#2d3a42');cg.addColorStop(1,'#6b8c9e');
ctx.fillStyle=cg;
ctx.beginPath();ctx.ellipse(0,e.h/2-9,3,6,0,0,Math.PI*2);ctx.fill();
ctx.fillStyle='#862323';
ctx.beginPath();ctx.ellipse(-13,-9,1.8,4,-0.3,0,Math.PI*2);ctx.fill();
ctx.beginPath();ctx.ellipse(13,-9,1.8,4,0.3,0,Math.PI*2);ctx.fill();
ctx.restore();
}

function spawnEnemy(){
const x=30+Math.random()*(W-60);
enemies.push({x:x,y:-30,w:28,h:34,speed:1.2+diffLevel*0.25+Math.random()*0.6,cooldown:60+Math.random()*60,hp:1});
}

function explode(x,y,color){
for(let i=0;i<22;i++){
const ang=Math.random()*Math.PI*2,sp=1+Math.random()*3.5;
particles.push({x,y,vx:Math.cos(ang)*sp,vy:Math.sin(ang)*sp,life:28+Math.random()*16,color:color||['#ff9d2e','#ff5a2e','#ffd24a','#9a9a9a'][Math.floor(Math.random()*4)],size:2+Math.random()*3});
}
}

function update(){
if(gameOver)return;
frame++;
clouds.forEach(c=>{c.y+=c.sp;if(c.y>H+40){c.y=-40;c.x=Math.random()*W;}});

if(keys['ArrowLeft']||keys['a']||keys['KeyA'])player.x-=player.speed;
if(keys['ArrowRight']||keys['d']||keys['KeyD'])player.x+=player.speed;
if(keys['ArrowUp']||keys['w']||keys['KeyW'])player.y-=player.speed;
if(keys['ArrowDown']||keys['s']||keys['KeyS'])player.y+=player.speed;
player.x=Math.max(20,Math.min(W-20,player.x));
player.y=Math.max(30,Math.min(H-20,player.y));

if(frame%4===0)smokeTrail.push({x:player.x+(Math.random()-0.5)*4,y:player.y+player.h/2,life:30,size:3+Math.random()*2});
smokeTrail.forEach(s=>{s.y+=1.5;s.life--;});
smokeTrail=smokeTrail.filter(s=>s.life>0);

if(player.cooldown>0)player.cooldown--;
if((keys['Space']||keys['fire'])&&player.cooldown<=0){
bullets.push({x:player.x-7,y:player.y-player.h/2,vy:-7});
bullets.push({x:player.x+7,y:player.y-player.h/2,vy:-7});
player.cooldown=10;
}
bullets.forEach(b=>b.y+=b.vy);
bullets=bullets.filter(b=>b.y>-10);

spawnTimer--;
if(spawnTimer<=0){
spawnEnemy();
spawnTimer=Math.max(28,70-diffLevel*4);
if(frame%600===0)diffLevel++;
}

enemies.forEach(e=>{
e.y+=e.speed;
e.cooldown--;
if(e.cooldown<=0&&e.y>0&&e.y<H-60){
eBullets.push({x:e.x,y:e.y+e.h/2,vy:3.2+diffLevel*0.2});
e.cooldown=70+Math.random()*50;
}
});
enemies=enemies.filter(e=>e.y<=H+40);

eBullets.forEach(b=>b.y+=b.vy);
eBullets=eBullets.filter(b=>b.y<H+10);

for(let i=bullets.length-1;i>=0;i--){
for(let j=enemies.length-1;j>=0;j--){
const b=bullets[i],e=enemies[j];
if(!e||!b)continue;
if(Math.abs(b.x-e.x)<e.w/2+4&&Math.abs(b.y-e.y)<e.h/2+4){
explode(e.x,e.y);
enemies.splice(j,1);
bullets.splice(i,1);
score+=10;
updateHud();
break;
}
}
}

for(let i=eBullets.length-1;i>=0;i--){
const b=eBullets[i];
if(Math.abs(b.x-player.x)<player.w/2&&Math.abs(b.y-player.y)<player.h/2){
eBullets.splice(i,1);
hitPlayer();
}
}
for(let j=enemies.length-1;j>=0;j--){
const e=enemies[j];
if(Math.abs(e.x-player.x)<(e.w+player.w)/2-6&&Math.abs(e.y-player.y)<(e.h+player.h)/2-6){
explode(e.x,e.y);
enemies.splice(j,1);
hitPlayer();
}
}

particles.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.vy+=0.05;p.life--;});
particles=particles.filter(p=>p.life>0);

if(lives<=0){
gameOver=true;
document.getElementById('finalScore').textContent='स्कोर: '+score;
document.getElementById('overlay').style.display='flex';
}
}

function hitPlayer(){
lives--;
explode(player.x,player.y,'#ff5a2e');
if(lives<0)lives=0;
updateHud();
}

function draw(){
let sky=ctx.createLinearGradient(0,0,0,H);
sky.addColorStop(0,'#3f6fa0');sky.addColorStop(1,'#7fa8c9');
ctx.fillStyle=sky;ctx.fillRect(0,0,W,H);
ctx.fillStyle='rgba(255,255,255,0.55)';
clouds.forEach(c=>{
ctx.beginPath();
ctx.ellipse(c.x,c.y,c.s,c.s*0.4,0,0,Math.PI*2);
ctx.ellipse(c.x+c.s*0.6,c.y+4,c.s*0.6,c.s*0.3,0,0,Math.PI*2);
ctx.ellipse(c.x-c.s*0.6,c.y+4,c.s*0.6,c.s*0.3,0,0,Math.PI*2);
ctx.fill();
});

smokeTrail.forEach(s=>{
ctx.fillStyle='rgba(200,200,200,'+(s.life/30*0.4)+')';
ctx.beginPath();ctx.arc(s.x,s.y,s.size,0,Math.PI*2);ctx.fill();
});

ctx.fillStyle='#ffd24a';
bullets.forEach(b=>{ctx.fillRect(b.x-1.5,b.y-6,3,10);});
ctx.fillStyle='#ff5a5a';
eBullets.forEach(b=>{ctx.fillRect(b.x-1.5,b.y-5,3,9);});

enemies.forEach(drawEnemyJet);
if(!gameOver)drawPlayerJet(player);

particles.forEach(p=>{
ctx.globalAlpha=Math.max(p.life/40,0);
ctx.fillStyle=p.color;
ctx.beginPath();ctx.arc(p.x,p.y,p.size,0,Math.PI*2);ctx.fill();
ctx.globalAlpha=1;
});
}

function loop(){
update();
draw();
requestAnimationFrame(loop);
}

window.addEventListener('keydown',e=>{keys[e.key]=true;keys[e.code]=true;if(e.code==='Space')e.preventDefault();});
window.addEventListener('keyup',e=>{keys[e.key]=false;keys[e.code]=false;});

function bindHold(id,key){
const el=document.getElementById(id);
const on=ev=>{ev.preventDefault();keys[key]=true;};
const off=ev=>{ev.preventDefault();keys[key]=false;};
el.addEventListener('touchstart',on);el.addEventListener('touchend',off);el.addEventListener('touchcancel',off);
el.addEventListener('mousedown',on);el.addEventListener('mouseup',off);el.addEventListener('mouseleave',off);
}
bindHold('bUp','ArrowUp');bindHold('bDown','ArrowDown');bindHold('bLeft','ArrowLeft');bindHold('bRight','ArrowRight');bindHold('bFire','fire');

document.getElementById('restartBtn').addEventListener('click',reset);

reset();
loop();
})();
</script>
</body>
</html>
