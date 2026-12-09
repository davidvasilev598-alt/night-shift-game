
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>NIGHT SHIFT 1.0</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#05060a;color:white;font-family:Arial;overflow:hidden}
button{background:#202735;color:white;border:1px solid #626b7a;border-radius:7px;padding:12px;font-weight:bold}
#game{height:100dvh;position:relative;overflow:hidden;background:radial-gradient(ellipse at center,#39333b,#10121a 65%,#050609)}
#start{position:absolute;inset:0;z-index:20;background:radial-gradient(#342d34,#08090e);display:flex;align-items:center;justify-content:center;text-align:center}
#start h1{font-size:48px;color:#c83d43;letter-spacing:5px;text-shadow:0 0 20px #a22}
#start button{background:#982b32;padding:16px 35px}
#stats{position:absolute;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;z-index:5;font-size:13px}
.stat{background:#080a10dd;padding:9px;border:1px solid #555;border-radius:6px}
#wall{position:absolute;inset:0 0 25%;background:linear-gradient(90deg,#11131b,#302d35,#11131b)}
#window{position:absolute;top:20%;left:27%;width:46%;height:34%;background:linear-gradient(#080b13,#20222b,#050609);border:9px solid #08090d;box-shadow:0 0 25px #000}
.door{position:absolute;top:23%;height:40%;width:15%;background:linear-gradient(90deg,#08090d,#292a31,#08090d);border:5px solid #08090d}
#ld{left:2%}#rd{right:2%}
.closed{background:repeating-linear-gradient(0deg,#555 0 8px,#222 9px 17px)!important}
#floor{position:absolute;bottom:0;width:100%;height:28%;background:repeating-linear-gradient(165deg,#28262c 0 3px,#15161d 4px 35px)}
#desk{position:absolute;bottom:9%;left:22%;width:56%;height:16%;background:linear-gradient(#514647,#17171c 35%,#07080b);clip-path:polygon(8% 0,92% 0,100% 100%,0 100%)}
#fan{position:absolute;bottom:26%;left:29%;font-size:40px;color:#aaa}
#monitor{position:absolute;bottom:25%;left:44%;width:13%;height:12%;background:#15212b;border:5px solid #050609}
.controls{position:absolute;top:66%;width:19%;display:flex;flex-direction:column;gap:7px;z-index:4}
#leftControls{left:1%}#rightControls{right:1%}
.controls button{font-size:10px;padding:10px 2px}
#camButton{position:absolute;bottom:10px;left:50%;transform:translateX(-50%);z-index:5;background:#26394b}
#cams{display:none;position:absolute;z-index:10;inset:5% 3% 8%;background:#101820;border:5px solid #58616b}
#cams.show{display:block}
#camView{height:70%;margin:10px;background:radial-gradient(#39434a,#080b10);display:flex;align-items:center;justify-content:center;font-size:90px}
#camTitle{position:absolute;top:20px;left:20px;background:#000b;padding:8px;font-size:12px}
#camButtons{display:grid;grid-template-columns:repeat(3,1fr);gap:5px;padding:5px 10px}
#camButtons button{font-size:11px;padding:10px 2px}
#closeCam{position:absolute;right:10px;top:10px}
#message{display:none;position:absolute;top:43%;left:50%;transform:translate(-50%,-50%);z-index:15;background:#000c;padding:15px;text-align:center}
#end{display:none;position:absolute;inset:0;background:#030306;z-index:30;align-items:center;justify-content:center;text-align:center}
#end.show{display:flex}
#end h1{color:#c43a40;font-size:42px}
</style>
</head>
<body>
<div id="game">
<div id="start"><div><h1>NIGHT SHIFT</h1><p>НІЧНА ЗМІНА ПОЧИНАЄТЬСЯ</p><button onclick="startGame()">НОВА ГРА</button><p style="color:#888;font-size:12px">Переживи ніч до 06:00</p></div></div>
<div id="wall"></div><div id="window"></div>
<div class="door" id="ld"></div><div class="door" id="rd"></div>
<div id="floor"></div><div id="desk"></div><div id="fan">✣</div><div id="monitor"></div>
<div id="stats"><div class="stat">НІЧ 1</div><div class="stat" id="clock">12 AM</div><div class="stat" id="power">⚡ 100%</div></div>
<div class="controls" id="leftControls">
<button onclick="light('left')">💡 СВІТЛО</button>
<button onclick="door('left')">ЛІВІ ДВЕРІ</button>
</div>
<div class="controls" id="rightControls">
<button onclick="light('right')">💡 СВІТЛО</button>
<button onclick="door('right')">ПРАВІ ДВЕРІ</button>
</div>
<button id="camButton" onclick="toggleCams()">📹 КАМЕРИ</button>
<div id="cams">
<button id="closeCam" onclick="toggleCams()">ЗАКРИТИ ✕</button>
<div id="camTitle">CAM 01 — СЦЕНА</div>
<div id="camView"> </div>
<div id="camButtons"></div>
</div>
<div id="message"></div>
<div id="end"><div><h1 id="endTitle">GAME OVER</h1><p id="endText">Тебе знайшли...</p><button onclick="location.reload()">ГРАТИ ЩЕ РАЗ</button></div></div>
</div>
<script>
const rooms=["CAM 01 — СЦЕНА","CAM 02 — ЗАЛ","CAM 03 — ЛІВИЙ КОРИДОР","CAM 04 — ПРАВИЙ КОРИДОР","CAM 05 — КОМІРЧИНА","CAM 06 — КУХНЯ"];
let active=false,power=100,hour=0,sec=0,camera=false,cam=0;
let doors={left:false,right:false},lights={left:false,right:false};
let monster=0,side="left",move=0;
const $=id=>document.getElementById(id);
rooms.forEach((name,i)=>{
let b=document.createElement("button");
b.textContent="CAM 0"+(i+1);
b.onclick=()=>{cam=i;renderCam()};
$("camButtons").appendChild(b);
});
function startGame(){
$("start").style.display="none";active=true;notify("12:00 AM — ЗМІНА ПОЧАЛАСЯ");
}
function notify(t){
$("message").textContent=t;$("message").style.display="block";
setTimeout(()=>$("message").style.display="none",1400);
}
function update(){
$("power").textContent="⚡ "+Math.max(0,Math.floor(power))+"%";
$("clock").textContent=(hour===0?12:hour)+" AM";
$("ld").classList.toggle("closed",doors.left);
$("rd").classList.toggle("closed",doors.right);
$("game").style.filter=(lights.left||lights.right)?"brightness(1.3)":"brightness(1)";
}
function door(s){
if(!active||power<=0)return;
doors[s]=!doors[s];update();
}
function light(s){
if(!active||power<=0)return;
lights[s]=!lights[s==="left"?"right":"left"];
lights[s]=!lights[s];
if((s==="left"&&side==="left"&&monster>=2)||(s==="right"&&side==="right"&&monster>=3)){
notify("ЩОСЬ СТОЇТЬ У КОРИДОРІ!");
}
update();
}
function toggleCams(){
if(!active)return;
camera=!camera;$("cams").classList.toggle("show",camera);
if(camera)renderCam();
}
function renderCam(){
$("camTitle").textContent=rooms[cam];
$("camView").textContent=monster===cam?"◉":"";
}
function gameOver(){
active=false;camera=false;$("cams").classList.remove("show");
$("end").classList.add("show");
}
setInterval(()=>{
if(!active)return;
sec++;
power-=.035+(doors.left?.06:0)+(doors.right?.06:0)+(camera?.04:0)+(lights.left?.07:0)+(lights.right?.07:0);
if(power<=0){power=0;doors.left=false;doors.right=false;lights.left=false;lights.right=false;notify("ЕЛЕКТРИКА ЗАКІНЧИЛАСЯ...");}
if(sec%15===0){
hour++;
if(hour>=6){active=false;$("endTitle").textContent="06:00";$("endText").textContent="ТИ ПЕРЕЖИВ ПЕРШУ НІЧ!";$("end").classList.add("show");}
}
move++;
if(move>=6&&active){
move=0;
if(Math.random()<.75){
monster=Math.min(5,monster+1);
side=monster<=2?"left":"right";
if(monster>=4){
if(doors[side]){monster=1;notify("УДАР У ДВЕРІ!");}
else gameOver();
}
}
}
update();
if(camera)renderCam();
},1000);
</script>
</body>
</html>

