<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Brikshya 💛 Anish</title>

<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Comic Sans MS', cursive;}
body{
  height:100vh;
  overflow:hidden;
  text-align:center;
  background:linear-gradient(135deg,#ffd6ec,#ffeabf,#ffc8dd,#fff0f5);
  background-size:400% 400%;
  animation:gradientBG 12s ease infinite;
}
@keyframes gradientBG{
  0%{background-position:0% 50%;}
  50%{background-position:100% 50%;}
  100%{background-position:0% 50%;}
}
h1{font-size:28px;color:white;text-shadow:0 0 15px #ff4da6;}
.question{font-size:22px;margin:20px;color:white;}
button{padding:12px 25px;font-size:18px;border:none;border-radius:25px;margin:10px;cursor:pointer;transition:0.3s;}
#yesBtn{background:#ff4da6;color:white;box-shadow:0 0 20px #ff4da6;}
#yesBtn:hover{transform:scale(1.2);}
#noBtn{background:white;color:#ff2e74;position:absolute;}
.popup{
  position:fixed;top:0;left:0;width:100%;height:100%;
  background:rgba(0,0,0,0.7);
  display:none;justify-content:center;align-items:center;
  color:white;font-size:22px;text-align:center;padding:20px;
}
.word{display:inline-block;opacity:0;animation:twinkle 1s infinite;}
@keyframes twinkle{
  0%,100%{text-shadow:0 0 5px gold;}
  50%{text-shadow:0 0 15px #ffd700,0 0 25px #ff4da6;}
}
.floating{position:absolute;font-size:30px;opacity:0.8;animation:floatRnd 10s infinite;}
@keyframes floatRnd{
  0%{transform:translate(0,0) scale(1);}
  50%{transform:translate(50px,-80px) scale(1.2);}
  100%{transform:translate(-50px,30px) scale(1);}
}
.heart{position:absolute;color:white;animation: float 6s linear forwards;}
@keyframes float{0%{transform:translateY(100vh);opacity:1;}100%{transform:translateY(-10vh);opacity:0;}}
.confetti{position:absolute;font-size:20px;animation:confettiAnim 3s forwards;}
@keyframes confettiAnim{0%{transform:translateY(0) rotate(0deg);opacity:1;}100%{transform:translateY(600px) rotate(360deg);opacity:0;}}
.ring{position:absolute;font-size:50px;top:50%;left:50%;transform:translate(-50%,-50%) scale(0);transition:0.8s;color:gold;text-shadow:0 0 15px gold;}
.ring.show{transform:translate(-50%,-50%) scale(1.2) rotate(-5deg);}
.star{position:absolute;color:white;font-size:16px;transform:rotate(45deg);animation:shoot 2s linear forwards;}
@keyframes shoot{0%{opacity:1;transform:translate(0,0) rotate(45deg);}100%{opacity:0;transform:translate(500px,-400px) rotate(45deg);}}
</style>
</head>

<body>

<h1>Brikshya 💛 Anish</h1>
<div class="question">Will you be my Valentine forever? 💌</div>

<button id="yesBtn">YES 💍</button>
<button id="noBtn">NO 💔</button>

<div class="popup" id="popup">
  <div>
    <h2 id="loveText"></h2>
    <div class="ring" id="ring">💍</div>
  </div>
</div>

<!-- Music -->
<iframe id="ytMusic" width="0" height="0" 
src="https://www.youtube.com/embed/Lc2z6z7kVQY?autoplay=1&loop=1&playlist=Lc2z6z7kVQY" 
allow="autoplay" style="display:none;"></iframe>

<script>
/* NO button */
let noBtn=document.getElementById("noBtn"),messages=["Try again 🥺","You're making me cry now 😭","Think again 💔"],idx=0;
noBtn.addEventListener("click",()=>{
  if(idx<messages.length){noBtn.innerText=messages[idx];noBtn.style.transform=`scale(${1-idx*0.2})`;idx++;}
  else noBtn.style.display="none";
  const x=Math.random()*(innerWidth-100),y=Math.random()*(innerHeight-50);
  noBtn.style.left=x+"px";noBtn.style.top=y+"px";
});

/* YES button */
let yesBtn=document.getElementById("yesBtn"),popup=document.getElementById("popup"),
 ytMusic=document.getElementById("ytMusic"),ring=document.getElementById("ring"),
loveText=document.getElementById("loveText");

yesBtn.addEventListener("click",()=>{
  document.querySelector("h1").style.display="none";
  document.querySelector(".question").style.display="none";
  yesBtn.style.display="none";noBtn.style.display="none";
  popup.style.display="flex";ring.classList.add("show");
  ytMusic.style.display="block";
  createHearts();createConfetti();createStars();createFloating();
  typeLoveText(`Baby, seeing you step into this new chapter of your life makes me so happy, but even in all the joy, I can’t imagine a day without you by my side. 💛
You are my safe place, my strength, my everything. I want to share every sunrise and every storm with you, build a home filled with laughter and love, create a family together, and grow old tracing each wrinkle as a memory of our journey. 💛
I’ve dreamed of this moment more than I can say… and before you ask me, I have to ask you first: Will you marry you? 💛`);
});

/* Hearts */
function createHearts(){for(let i=0;i<40;i++){const h=document.createElement("div");h.className="heart";h.innerText=Math.random()>0.5?"💛":"✨";h.style.left=Math.random()*100+"vw";h.style.fontSize=(15+Math.random()*20)+"px";document.body.appendChild(h);setTimeout(()=>h.remove(),6000);}}

/* Confetti */
function createConfetti(){for(let i=0;i<50;i++){const c=document.createElement("div");c.className="confetti";c.innerText=Math.random()>0.5?"✨":"💖";c.style.left=Math.random()*100+"vw";c.style.fontSize=(10+Math.random()*20)+"px";document.body.appendChild(c);setTimeout(()=>c.remove(),3000);}}

/* Stars */
function createStars(){for(let i=0;i<10;i++){setTimeout(()=>{const s=document.createElement("div");s.className="star";s.innerText="✨";s.style.left=Math.random()*100+"vw";s.style.top=Math.random()*50+"vh";document.body.appendChild(s);setTimeout(()=>s.remove(),2000);},i*500);}}

/* Floating couples */
function createFloating(){
  for(let i=0;i<8;i++){const f=document.createElement("div");f.className="floating";f.innerText="💑";f.style.left=Math.random()*100+"vw";f.style.top=Math.random()*100+"vh";document.body.appendChild(f);}
}

/* Type love text */
function typeLoveText(text){
  loveText.innerHTML="";
  const words=text.split(" ");
  words.forEach((w,i)=>{setTimeout(()=>{
    const span=document.createElement("span");
    span.className="word";span.innerText=w+" ";
    loveText.appendChild(span);
  },i*700);});
}
</script>

</body>
</html># Valentine-....
