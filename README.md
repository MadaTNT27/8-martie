# 8-martie
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>La mulți ani de 8 Martie ❤️</title>

<style>

body{
margin:0;
overflow:hidden;
font-family:Georgia,serif;
background:linear-gradient(#ffb6a3,#ffd6c9,#ffe9e0);
height:100vh;
}

/* SOARE */

.sun{
position:absolute;
bottom:8%;
left:50%;
width:140px;
height:140px;
background:radial-gradient(circle,#fff4a3,#ffb347);
border-radius:50%;
transform:translateX(-50%);
box-shadow:0 0 150px rgba(255,200,120,0.9);
animation:sunmove 20s infinite alternate;
}

@keyframes sunmove{
0%{bottom:5%;}
100%{bottom:18%;}
}

/* COPAC */

.tree{
position:absolute;
bottom:0;
left:50%;
transform:translateX(-50%);
font-size:60px;
}

/* FLOARE APARE */

.bloom{
position:absolute;
font-size:26px;
opacity:0;
animation:bloom 2s forwards;
}

@keyframes bloom{
from{
transform:scale(0);
opacity:0;
}
to{
transform:scale(1);
opacity:1;
}
}

/* SCRISOARE */

.letter{
position:absolute;
top:50%;
left:50%;
transform:translate(-50%,-50%);
background:white;
padding:30px;
border-radius:15px;
max-width:320px;
text-align:center;
box-shadow:0 10px 50px rgba(0,0,0,0.35);
display:none;
animation:fade 2s;
}

@keyframes fade{
from{opacity:0; transform:translate(-50%,-40%)}
to{opacity:1; transform:translate(-50%,-50%)}
}

button{
margin-top:20px;
padding:12px 22px;
border:none;
border-radius:20px;
background:#ff5c8a;
color:white;
font-size:16px;
}

/* PETALE */

.petal{
position:absolute;
font-size:22px;
pointer-events:none;
animation:fall 4s linear;
}

@keyframes fall{
0%{transform:translateY(-10px)}
100%{transform:translateY(90vh)}
}

/* FINAL */

.final{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
background:rgba(0,0,0,0.6);
color:white;
display:none;
align-items:center;
justify-content:center;
font-size:42px;
text-align:center;
flex-direction:column;
animation:fade 3s;
}

/* STELE */

.star{
position:absolute;
width:2px;
height:2px;
background:white;
animation:twinkle 2s infinite alternate;
}

@keyframes twinkle{
from{opacity:0.2}
to{opacity:1}
}

</style>
</head>

<body>

<div class="sun"></div>
<div class="tree">🌳</div>

<div class="letter" id="letter">

<h2>La mulți ani de 8 Martie ❤️</h2>

<p>

La mulți ani de 8 Martie, iubirea mea.

Îți doresc o primăvară plină de lumină, zâmbete și momente frumoase,
exact așa cum ești tu pentru mine.

Vreau să știi că mă simt cel mai norocos om din lume
pentru că faci parte din viața mea.

Prezența ta îmi face zilele mai frumoase,
iar zâmbetul tău îmi aduce liniște și fericire.

Îți mulțumesc că exiști,
că îmi ești alături
și că faci lumea mea mai bună doar prin simplul fapt că ești tu.

Sper ca fiecare zi din viața ta să fie plină de iubire,
iar eu voi fi mereu aici să te fac să te simți apreciată,
iubită și specială.

La mulți ani, floarea mea. ❤️

</p>

<button onclick="magic()">Deschide momentul nostru ✨</button>

</div>

<div class="final" id="final">
TE IUBESC ❤️
</div>

<iframe width="0" height="0"
src="https://www.youtube.com/embed/izGwDsrQ1eQ?autoplay=1&loop=1&playlist=izGwDsrQ1eQ"
allow="autoplay">
</iframe>

<script>

const letter=document.getElementById("letter");
const final=document.getElementById("final");

/* COPACUL INFLORSTE */

function bloomTree(){

for(let i=0;i<80;i++){

setTimeout(()=>{

const f=document.createElement("div");

f.className="bloom";
f.innerHTML="🌸";

f.style.left=(40+Math.random()*20)+"vw";
f.style.top=(40+Math.random()*30)+"vh";

document.body.appendChild(f);

},i*80);

}

}

bloomTree();

/* SCRISOAREA */

setTimeout(()=>{
letter.style.display="block";
},3500);

/* TOUCH PETALS */

document.addEventListener("touchstart",e=>{
createPetal(e.touches[0].clientX,e.touches[0].clientY);
});

document.addEventListener("mousemove",e=>{
sparkle(e.clientX,e.clientY);
});

function createPetal(x,y){

const p=document.createElement("div");
p.className="petal";
p.innerHTML="🌸";

p.style.left=x+"px";
p.style.top=y+"px";

document.body.appendChild(p);

setTimeout(()=>p.remove(),4000);

}

/* SPARKLE */

function sparkle(x,y){

const s=document.createElement("div");
s.className="star";

s.style.left=x+"px";
s.style.top=y+"px";

document.body.appendChild(s);

setTimeout(()=>s.remove(),1000);

}

/* MOMENT MAGIC */

function magic(){

letter.style.display="none";

/* PETALS FROM TREE */

for(let i=0;i<100;i++){

setTimeout(()=>{

const p=document.createElement("div");

p.className="petal";

p.innerHTML="🌸";

p.style.left=(50+Math.random()*30-15)+"vw";

p.style.top="35vh";

document.body.appendChild(p);

setTimeout(()=>p.remove(),4000);

},i*30);

}

/* A ❤️ M */

drawLetterA();

setTimeout(()=>{
drawHeart();
},1500);

setTimeout(()=>{
drawLetterM();
},3000);

}

/* A */

function drawLetterA(){

for(let i=0;i<30;i++){

setTimeout(()=>{

const p=document.createElement("div");
p.className="petal";
p.innerHTML="🌸";

let x=40+i*0.3;
let y=60-Math.abs(i-15)*1;

p.style.left=x+"vw";
p.style.top=y+"vh";

document.body.appendChild(p);

},i*40);

}

}

/* HEART */

function drawHeart(){

for(let i=0;i<80;i++){

setTimeout(()=>{

const p=document.createElement("div");
p.className="petal";
p.innerHTML="🌸";

let angle=i*(Math.PI*2/80);

let x=50+15*Math.pow(Math.sin(angle),3);

let y=50-(10*Math.cos(angle)-5*Math.cos(2*angle)-2*Math.cos(3*angle)-Math.cos(4*angle));

p.style.left=x+"vw";
p.style.top=y+"vh";

document.body.appendChild(p);

},i*20);

}

}

/* M */

function drawLetterM(){

for(let i=0;i<30;i++){

setTimeout(()=>{

const p=document.createElement("div");
p.className="petal";
p.innerHTML="🌸";

let x=60+i*0.2;
let y=60-Math.abs((i%15)-7)*1;

p.style.left=x+"vw";
p.style.top=y+"vh";

document.body.appendChild(p);

},i*40);

}

/* CER CU STELE */

setTimeout(()=>{

for(let i=0;i<200;i++){

const s=document.createElement("div");
s.className="star";

s.style.left=Math.random()*100+"vw";
s.style.top=Math.random()*100+"vh";

document.body.appendChild(s);

}

final.style.display="flex";

},2000);

}

</script>

</body>
</html>
