<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>DOOM ENGINE FULL</title>
<style>
body{margin:0;background:black;overflow:hidden;}
canvas{display:block;}
#hud{position:fixed;bottom:10px;left:10px;color:red;font-family:monospace;font-size:22px;}
#pauseBtn{position:fixed;top:10px;right:10px;padding:10px;background:red;color:black;font-weight:bold;border:none;}
#flash{position:fixed;top:0;left:0;width:100%;height:100%;background:red;opacity:0;pointer-events:none;}

/* ===== TELA DE MORTE ===== */
#deathScreen{
  position:fixed;
  top:0; left:0;
  width:100%;
  height:100%;
  background:black;
  color:red;
  display:none;
  align-items:center;
  justify-content:center;
  flex-direction:column;
  font-family:monospace;
  font-size:60px;
  z-index:9999;
}

#deathScreen button{
  margin-top:20px;
  padding:15px 50px;
  font-size:25px;
  background:red;
  border:none;
  color:black;
  font-weight:bold;
  cursor:pointer;
}
</style>
</head>
<body>

<canvas id="game"></canvas>
<div id="hud"></div>
<button id="pauseBtn">PAUSE</button>
<div id="flash"></div>

<!-- TELA DE MORTE -->
<div id="deathScreen">
  <h1>YOU ARE DEAD</h1>
  <button onclick="location.reload()">RESTART</button>
</div>

<script>
const c=document.getElementById("game"),ctx=c.getContext("2d");
c.width=innerWidth;c.height=innerHeight;

// MAPA
const map=[
"111111111111111",
"100000000000001",
"100011111111001",
"100000000000001",
"101111111110001",
"100000000000001",
"111111111111111"
];
const tile=64;

// PLAYER
let px=200,py=200,pa=0,vx=0,vy=0,hp=100,ammo=999;
const accel=0.4,friction=0.85,maxSpeed=6,turnSpeed=0.04;
let paused=false;

// INIMIGOS
let enemies=[
{x:600,y:300,hp:5,lastHit:0},
{x:800,y:500,hp:5,lastHit:0}
];

let keys={};

// -------------------- RAYCAST --------------------
function castRay(a){
 let sin=Math.sin(a),cos=Math.cos(a);
 for(let d=0;d<1000;d+=4){
  let x=px+cos*d,y=py+sin*d;
  let mx=Math.floor(x/tile),my=Math.floor(y/tile);
  if(map[my]&&map[my][mx]=="1") return d;
 }
 return 1000;
}

// -------------------- 3D --------------------
function draw3D(){
 ctx.fillStyle="black";
 ctx.fillRect(0,0,c.width,c.height);
 for(let i=0;i<c.width;i++){
  let a=pa-0.5+i/c.width;
  let d=castRay(a);
  let h=12000/d;
  let shade=255-d/4;
  ctx.fillStyle=`rgb(${shade},0,0)`;
  ctx.fillRect(i,c.height/2-h/2,1,h);
 }
}

// -------------------- ENEMIES SPRITE --------------------
function drawEnemies(){
 enemies.forEach(e=>{
  let dx=e.x-px,dy=e.y-py;
  let dist=Math.sqrt(dx*dx+dy*dy);
  let angle=Math.atan2(dy,dx)-pa;
  let sx=(angle+0.5)*c.width;
  let size=400/dist;
  ctx.fillStyle="lime";
  ctx.fillRect(sx-size/2,c.height/2-size/2,size,size);
 });
}

// -------------------- MINIMAP --------------------
function drawMiniMap(){
 const scale=0.2;
 const size=map.length*tile*scale;
 ctx.fillStyle="black";
 ctx.fillRect(10,10,size,size);

 for(let y=0;y<map.length;y++){
  for(let x=0;x<map[0].length;x++){
   if(map[y][x]=="1"){
    ctx.fillStyle="red";
    ctx.fillRect(10+x*tile*scale,10+y*tile*scale,tile*scale,tile*scale);
   }
  }
 }
 ctx.fillStyle="yellow";
 ctx.fillRect(10+px*scale-3,10+py*scale-3,6,6);
}

// -------------------- COLISÃO --------------------
function canMove(nx,ny){
 let mx=Math.floor(nx/tile),my=Math.floor(ny/tile);
 return map[my] && map[my][mx]=="0";
}

// -------------------- INIMIGOS --------------------
function updateEnemies(time){
 enemies.forEach(e=>{
  let dx=px-e.x,dy=py-e.y;
  let d=Math.sqrt(dx*dx+dy*dy);
  if(d>80){
   e.x+=dx/d*1.0;
   e.y+=dy/d*1.0;
  } else {
   if(time-e.lastHit>800){
    hp-=10;
    flash();
    e.lastHit=time;
   }
  }
 });
}

// -------------------- FLASH DANO --------------------
function flash(){
 let f=document.getElementById("flash");
 f.style.opacity=0.5;
 setTimeout(()=>f.style.opacity=0,100);
}

// -------------------- SHOOT --------------------
function shoot(){
 enemies.forEach(e=>{
  let dx=e.x-px,dy=e.y-py;
  let angle=Math.atan2(dy,dx);
  if(Math.abs(angle-pa)<0.15){
   e.hp--;
  }
 });
 enemies=enemies.filter(e=>e.hp>0);
}

// -------------------- SAVE / LOAD --------------------
function saveGame(){
 localStorage.setItem("doomSave",JSON.stringify({px,py,pa,hp,ammo,enemies}));
 alert("GAME SAVED");
}
function loadGame(){
 let d=JSON.parse(localStorage.getItem("doomSave"));
 if(!d) return alert("NO SAVE");
 px=d.px;py=d.py;pa=d.pa;hp=d.hp;ammo=d.ammo;enemies=d.enemies;
 alert("GAME LOADED");
}

// -------------------- INPUT --------------------
document.addEventListener("keydown",e=>{
 keys[e.key]=true;
 if(e.key==" ") shoot();
 if(e.key=="p") paused=!paused;
 if(e.key=="k") saveGame();
 if(e.key=="l") loadGame();
});
document.addEventListener("keyup",e=>keys[e.key]=false);

document.getElementById("pauseBtn").onclick=()=>paused=!paused;

// -------------------- LOOP --------------------
let last=performance.now();
function loop(time){
 let dt=(time-last)/16; last=time;
 if(!paused){

  if(keys["a"]||keys["ArrowLeft"]) pa-=turnSpeed;
  if(keys["d"]||keys["ArrowRight"]) pa+=turnSpeed;

  if(keys["w"]||keys["ArrowUp"]){ vx+=Math.cos(pa)*accel; vy+=Math.sin(pa)*accel; }
  if(keys["s"]||keys["ArrowDown"]){ vx-=Math.cos(pa)*accel; vy-=Math.sin(pa)*accel; }

  let speed=Math.sqrt(vx*vx+vy*vy);
  if(speed>maxSpeed){ vx=vx/speed*maxSpeed; vy=vy/speed*maxSpeed; }

  let nx=px+vx*dt, ny=py+vy*dt;
  if(canMove(nx,py)) px=nx;
  if(canMove(px,ny)) py=ny;

  vx*=friction; vy*=friction;

  updateEnemies(time);
 }

 draw3D();
 drawEnemies();
 drawMiniMap();

 document.getElementById("hud").innerText=`HP:${Math.floor(hp)} AMMO:${ammo} | P=PAUSE K=SAVE L=LOAD`;

 // ===== TELA DE MORTE =====
 if(hp<=0){
  paused=true;
  document.getElementById("deathScreen").style.display="flex";
  return;
 }

 requestAnimationFrame(loop);
}
loop(last);
</script>

</body>
</html>
