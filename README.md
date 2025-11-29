<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>🎁 Draai en Win — Gazelle eBike</title>

<!-- Facebook Pixel Base Code -->
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID'); 
  fbq('track', 'PageView');
</script>
<noscript>
  <img height="1" width="1" style="display:none"
       src="https://www.facebook.com/tr?id=YOUR_PIXEL_ID&ev=PageView&noscript=1"/>
</noscript>

<style>
body { font-family: Arial, sans-serif; text-align: center; background:#eef3f8; margin:0; }
header { background:white; padding:14px 0; margin-bottom:10px; border-bottom:1px solid #d7dce3; }
header img { height:70px; }
#quizBox, .quiz-step { padding:22px; border:1px solid #d7dce3; border-radius:14px; background:#ffffff; max-width:650px; margin:25px auto; }
.quiz-question { margin:18px 0; font-size:20px; font-weight:bold; }
.quiz-option { margin:6px 0; text-align:left; font-size:18px; }
.quiz-btn { margin-top:20px; padding:12px 26px; background:#0077c0; color:white; border:none; cursor:pointer; font-size:18px; border-radius:12px; }
#wheelBox { padding:22px; border:1px solid #d7dce3; border-radius:14px; background:#ffffff; max-width:650px; margin:25px auto; display:none; }
@keyframes gazelleGlow { 0% { filter: drop-shadow(0 0 4px #0077c0); } 50% { filter: drop-shadow(0 0 12px #f16522); } 100% { filter: drop-shadow(0 0 4px #0077c0); } }
@keyframes wheelLight { 0% { stroke:#0077c0; } 50% { stroke:#f16522; } 100% { stroke:#0077c0; } }
.arrow-down { width:0;height:0; border-left:22px solid transparent; border-right:22px solid transparent; border-top:28px solid #f16522; margin:10px auto 12px; }
#centerBtnCircle { cursor:pointer; animation: gazelleGlow 2.4s infinite; }
.confetti-piece{ position:fixed; width:12px; height:12px; pointer-events:none; animation:confetti-fall 3s linear forwards; }
@keyframes confetti-fall{ 0%{transform:translateY(-20px) rotate(0deg);} 100%{transform:translateY(100vh) rotate(720deg);} }
#resultPage { display:none; padding:25px; max-width:650px; margin:25px auto; background:#fff; border-radius:16px; }
#claimBtn { padding:15px 28px; background:#0077c0; color:#fff; border-radius:12px; font-size:20px; font-weight:bold; cursor:pointer; border:none; animation:pulse 1.4s infinite ease-in-out; }
@keyframes pulse { 0%{transform:scale(1);} 50%{transform:scale(1.08);} 100%{transform:scale(1);} }
</style>
</head>
<body>

<header>
    <img src="https://imgur.com/x13N16t.png">
</header>

<div id="step1" class="quiz-step">
    <h2>🎄 Win een Gazelle eBike!</h2>
    <p>Beantwoord de 3 vragen om het prijzenrad te ontgrendelen.</p>
    <div class="quiz-question">1️⃣ Wat kun je winnen tijdens de feestdagen?</div>
    <div class="quiz-option"><input type="radio" name="q1" value="0"> Een hoed</div>
    <div class="quiz-option"><input type="radio" name="q1" value="1"> Een Gazelle eBike</div>
    <div class="quiz-option"><input type="radio" name="q1" value="0"> Een kunstmatige kerstboom</div>
    <button class="quiz-btn" onclick="nextStep(1)">Volgende ➜</button>
</div>

<div id="step2" class="quiz-step" style="display:none;">
    <h2>Vraag 2 van 3</h2>
    <div class="quiz-question">2️⃣ Hoeveel vragen heeft deze quiz?</div>
    <div class="quiz-option"><input type="radio" name="q2" value="1"> 3 vragen</div>
    <div class="quiz-option"><input type="radio" name="q2" value="0"> 10 vragen</div>
    <div class="quiz-option"><input type="radio" name="q2" value="0"> 1 vraag</div>
    <button class="quiz-btn" onclick="nextStep(2)">Volgende ➜</button>
</div>

<div id="step3" class="quiz-step" style="display:none;">
    <h2>Laatste vraag!</h2>
    <div class="quiz-question">3️⃣ Wat moet je doen na de quiz?</div>
    <div class="quiz-option"><input type="radio" name="q3" value="1"> Aan het rad draaien</div>
    <div class="quiz-option"><input type="radio" name="q3" value="0"> De pagina sluiten</div>
    <div class="quiz-option"><input type="radio" name="q3" value="0"> Een e-mail sturen</div>
    <button class="quiz-btn" onclick="unlockWheel()">Ontgrendel het Rad 🎁</button>
</div>

<div id="wheelBox">
<h2>🎁 Draai en Win — Exclusief Gazelle eBike!</h2>
<p>Win vandaag jouw premium Gazelle eBike! Slechts 1 draai nodig!</p>
<div class="arrow-down"></div>
<div id="wheelWrap">
<svg id="wheel" viewBox="0 0 400 400" style="width:100%;max-width:400px;transition:5s;">
<defs>
<linearGradient id="gazelleGradient" x1="0%" y1="0%" x2="100%" y2="100%">
  <stop offset="0%" stop-color="#0077c0" />
  <stop offset="100%" stop-color="#f16522" />
</linearGradient>
</defs>
<g transform="translate(200,200)">
<circle r="200" fill="none" stroke="url(#gazelleGradient)" stroke-width="10" style="animation: wheelLight 3s infinite;"></circle>
<path d="M0 0 L200 0 A200 200 0 0 1 61.8 190.2 Z" fill="#eef7ff"></path>
<path d="M0 0 L61.8 190.2 A200 200 0 0 1 -161.8 117.5 Z" fill="#fff2ea"></path>
<path d="M0 0 L-161.8 117.5 A200 200 0 0 1 -161.8 -117.5 Z" fill="#eef7ff"></path>
<path d="M0 0 L-161.8 -117.5 A200 200 0 0 1 61.8 -190.2 Z" fill="#fff2ea"></path>
<path d="M0 0 L61.8 -190.2 A200 200 0 0 1 200 0 Z" fill="#eef7ff"></path>
<image href="https://imgur.com/PbJxAXS.png" x="70" y="-65" width="130" height="130" transform="rotate(36)"></image>
<image href="https://imgur.com/sk3MUJU.png" x="70" y="-65" width="130" height="130" transform="rotate(108)"></image>
<image href="https://imgur.com/97LMtA1.png" x="70" y="-65" width="130" height="130" transform="rotate(180)"></image>
<image href="https://imgur.com/4NWUioN.png" x="70" y="-65" width="130" height="130" transform="rotate(252)"></image>
<image href="https://imgur.com/nbeGa5Z.png" x="70" y="-65" width="130" height="130" transform="rotate(324)"></image>
<circle cx="0" cy="0" r="60" fill="white"></circle>
<image href="https://imgur.com/x13N16t.png" x="-38" y="-38" width="76" height="76"></image>
<circle id="centerBtnCircle" cx="0" cy="0" r="40" fill="#f16522" opacity="0.85"></circle>
<text x="0" y="8" text-anchor="middle" font-size="18" fill="white" font-weight="bold">DRAAI</text>
</g>
</svg>
</div>
<p style="color:#0077c0;font-weight:bold;">📣 Jouw Gazelle eBike wacht op jou…</p>
</div>

<div id="resultPage">
<img src="https://imgur.com/x13N16t.png" style="height:80px;margin-bottom:14px;">
<h2>🎉 Gefeliciteerd!</h2>
<p>Je hebt een exclusieve Gazelle eBike aanbieding gewonnen!</p>
<img id="prizeImg" src="https://imgur.com/idM8bKQ.png" style="width:260px;border-radius:10px;margin:12px 0;">
<h3 id="prizeName" style="color:#0077c0;">Gazelle eBike — Direct Leverbaar!</h3>
<p style="font-size:18px;color:#333;">
Profiteer NU van onze exclusieve online korting.  
Alleen vandaag geldig — mis deze kans niet!
</p>
<a href="https://tmstrack.com/?a=70269&c=413881" target="_blank">
<button id="claimBtn">🎁Claim jouw Gazelle aanbieding</button>
</a>
</div>

<script>
/* QUIZ STEPS */
function nextStep(step){
    let selected = document.querySelector(`input[name="q${step}"]:checked`);
    if(!selected){ alert("Selecteer een antwoord."); return; }
    if(selected.value !== "1"){ alert("Fout antwoord. Probeer opnieuw."); return; }
    document.getElementById("step"+step).style.display="none";
    document.getElementById("step"+(step+1)).style.display="block";
}
function unlockWheel(){
    let q3 = document.querySelector('input[name="q3"]:checked');
    if(!q3){ alert("Selecteer een antwoord."); return; }
    if(q3.value !== "1"){ alert("Fout antwoord. Probeer opnieuw."); return; }
    document.getElementById("step3").style.display="none";
    document.getElementById("wheelBox").style.display="block";
}

/* WHEEL SPIN */
const wheel=document.getElementById("wheel");
const centerBtn=document.getElementById("centerBtnCircle");
let spinning=false;
const bikes=[
 {name:"Gazelle Urban", img:"https://imgur.com/PbJxAXS.png"},
 {name:"Gazelle Speed", img:"https://imgur.com/sk3MUJU.png"},
 {name:"Gazelle City", img:"https://imgur.com/97LMtA1.png"},
 {name:"Gazelle Cruise", img:"https://imgur.com/4NWUioN.png"},
 {name:"Gazelle Move", img:"https://imgur.com/nbeGa5Z.png"}
];
function spinWheel(){
 if(spinning) return;
 spinning=true;
 let winIndex = Math.floor(Math.random()*5);
 let sectorAngle = 360 / bikes.length;
 let target = 7*360 + (360 - winIndex * sectorAngle - sectorAngle/2);
 wheel.style.transform = `rotate(${target}deg)`;
 setTimeout(()=>{
   document.getElementById("wheelBox").style.display="none";
   document.getElementById("resultPage").style.display="block";
   document.getElementById("prizeImg").src = bikes[winIndex].img;
   document.getElementById("prizeName").innerText = bikes[winIndex].name + " — Direct Leverbaar!";
   launchConfetti();
   spinning=false;
 },5200);
}
centerBtn.addEventListener("click", spinWheel);

function launchConfetti(){
 for(let i=0;i<120;i++){
   const c=document.createElement("div");
   c.className="confetti-piece";
   c.style.left=Math.random()*100+"%";
   c.style.background=`hsl(${Math.random()*360},80%,55%)`;
   c.style.animationDuration=(2+Math.random()*1.5)+"s";
   document.body.appendChild(c);
   setTimeout(()=>c.remove(),4000);
 }
}

/* FACEBOOK PIXEL EVENT */
document.getElementById("claimBtn").addEventListener("click", function() {
    fbq('track', 'Purchase', {
        value: 1.00,
        currency: 'EUR'
    });
});
</script>

<script type="text/javascript">var _Hasync= _Hasync|| [];
_Hasync.push(['Histats.start', '1,4993056,4,1,120,40,00011111']);
_Hasync.push(['Histats.fasi', '1']);
_Hasync.push(['Histats.track_hits', '']);
(function() {
var hs = document.createElement('script'); hs.type = 'text/javascript'; hs.async = true;
hs.src = ('//s10.histats.com/js15_as.js');
(document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(hs);
})();</script>

</body>
</html>
