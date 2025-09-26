<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Interactive Surprise</title>
<link href="https://fonts.googleapis.com/css2?family=Patrick+Hand&display=swap" rel="stylesheet">
<style>
body { font-family: 'Patrick Hand', cursive; text-align: center; background: linear-gradient(270deg,#ffd1dc,#ffe0f7,#cce0ff,#ffd1dc); background-size:800% 800%; animation:gradientBG 20s ease infinite; color:#333; padding:20px; overflow-x:hidden;}
@keyframes gradientBG {0%{background-position:0% 50%;}50%{background-position:100% 50%;}100%{background-position:0% 50%;}}
.hidden {display:none; opacity:0; transition:opacity 1s ease, transform 1s ease;}
.visible {display:block; opacity:1; transform:translateY(0);}
.card {background: linear-gradient(to right,#fff1f5,#f0faff); border-radius:15px; padding:20px; margin:20px auto; max-width:600px; box-shadow:0 0 20px rgba(0,0,0,0.1); text-align:left; position:relative; overflow:hidden;}
.card img.sticker-small {width:30px; position:absolute; animation:float 3s ease-in-out infinite;}
@keyframes float {0%{transform:translateY(0);}50%{transform:translateY(-15px);}100%{transform:translateY(0);}}
button {padding:10px 25px; margin:10px; font-size:16px; border-radius:15px; border:none; cursor:pointer; background:#ff69b4; color:white; transition: transform 0.3s, box-shadow 0.3s, background 0.3s;}
button:hover {transform:scale(1.15); box-shadow:0 0 15px pink; background:#ff85c1;}
.game-area {margin:20px auto; max-width:400px; min-height:120px; position:relative; background: rgba(255,255,255,0.3); border-radius:15px;}
.falling-heart {width:25px; height:25px; position:absolute; cursor:pointer; animation:fall 4s linear forwards;}
@keyframes fall{0%{top:-20px;}100%{top:100%;}}
.confetti-piece { position: absolute; width:10px; height:10px; animation: confettiFall 3s linear forwards; }
@keyframes confettiFall { 0% {top:-10px;} 100%{top:100%;} }
</style>
</head>
<body>

<!-- Screen 0: Loading -->
<div id="screen0" class="visible">
<img src="https://tse4.mm.bing.net/th/id/OIP.bYOloyhAT_5fId6oRl2qUQHaHj?w=920&h=939&rs=1&pid=ImgDetMain&o=7&rm=3" style="width:200px;" alt="Cat Loading">
<h2>Loading... please wait 🦭ིྀ</h2>
</div>

<!-- Screen 1: Cake -->
<div id="screen1" class="card hidden">
<img src="https://pngfre.com/wp-content/uploads/cake-poster.png" style="width:200px;" alt="Cake">
    <h2>Cake for you! 𖦹 ׂ 𓈒 🥞 ／ ⋆ ۪</h2>
<br>
<button onclick="nextScreen(2); createConfetti();">thankuu bolna meko cake ke liye smjhe nhi toh muh tod dungi...apka</button>
</div>

<!-- Screen 2: Take Care Note -->
<div id="screen2" class="card hidden">
<p>Take care of yourself 🌸, stay happy 🌻, don’t overthink 👉✨. Hug yourself 🤗, and enjoy little joys 🌟. Remember you’re important! </p>
<img src="https://tse3.mm.bing.net/th/id/OIP.RcVi3ynmNboDBE-qQ5eBYgHaHa?pid=ImgDet&w=474&h=474&rs=1&o=7&rm=3" class="sticker-small" style="top:10px; left:10px;">
<br>
<button onclick="nextScreen(3)">manii be like mai toh krunga overthinking😏</button>
</div>

<!-- Screen 3: Mini Game -->
<div id="screen3" class="hidden">
<p>Catch the falling hearts ❤ Click fast!</p>
<div id="game" class="game-area"></div>
</div>

<!-- Screen 4: Long Day Special Note -->
<div id="screen4" class="card hidden">
<p>I know… I didn’t wish you on your birthday 🎂, but do you know why?
Because I don’t need just one day to celebrate you 💖.
For me, every single day feels special whenever I talk to you ✨.
Your presence itself makes ordinary moments extraordinary 🌟.
So, even without a birthday wish, you should know that you matter to me every day 🌸. Every day is special with you 🌈. Smile ♡, laugh, eat something sweet 🍰♡ ༘*.ﾟ🧸🎀, and enjoy little things ✨. Remember—your happiness matters the most. Bekarrr ho ap bhtttt jyd wale careless 😼</p>
<img src="https://mochi-blog.s3-ap-southeast-1.amazonaws.com/img/mochi_1024_noshadow.png" class="sticker-small" style="top:20px; left:30px;">
<br>
<button onclick="nextScreen(5)">Next</button>
</div>

<!-- Screen 5: Heartless Question -->
<div id="screen5" class="hidden">
<h2>Are you heartless? 🥱 heartless ho na ap..</h2>
<button onclick="nextScreen(6)">Yes</button>
<button onclick="nextScreen(6)">Hnji</button>
</div>

<!-- Screen 6: Aww gud boy -->
<div id="screen6" class="hidden">
<h1>Aww gud boy! 💗ྀི</h1>
<button onclick="nextScreen(7)">Next</button>
</div>

<!-- Screen 7: One smile for me plzz? -->
<div id="screen7" class="card hidden">
<h2>One smile for me plzz? ˚.🎀༘⋆</h2>
<button onclick="nextScreen(8)">Na</button>
<button onclick="nextScreen(8)">Hm</button>
<button onclick="nextScreen(8)">Ok</button>
</div>

<!-- Screen 8: Angry cat animation -->
<div id="screen8" class="card hidden">
<img src="https://png.pngtree.com/png-vector/20230424/ourlarge/pngtree-angry-cat-vector-png-image_6726882.png" style="width:200px;" alt="Angry Cat">
<p>Dil se smile karo nahi toh fek dungi… mountain se 😼</p>
<button onclick="nextScreen(9)">Next</button>
</div>

<!-- Screen 9: Final note -->
<div id="screen9" class="card hidden">
<p>Suniye... na... heartless person... noii kuch mai toh bss bol rhi thi.  
Aur kuch nahi hai… Haathon mein dard ho gaya, mera bye… bekar insaan 🖤😭  
Ap toh bhtt jyd heartless ho jiii apne accept bhi kr liya 😭😭😭 ab mera ky hoga ek insaan voh bhi heartless...</p>
</div>

<script>
// Automatic loading transition
setTimeout(()=>{ nextScreen(1); },3000);

// Function to switch screens
function nextScreen(n){
    const screens = [0,1,2,3,4,5,6,7,8,9];
    screens.forEach(i=>{
        document.getElementById("screen"+i).classList.remove("visible");
        document.getElementById("screen"+i).classList.add("hidden");
    });
    document.getElementById("screen"+n).classList.remove("hidden");
    document.getElementById("screen"+n).classList.add("visible");
    if(n===3){ startGame(); }
}

// Mini Game
function startGame(){
    let gameArea = document.getElementById('game');
    let heartsCount = 0;
    let gameInterval = setInterval(() => {
        if(heartsCount>=10){
            clearInterval(gameInterval);
            alert("Game Complete! Next screen unlocked.");
            nextScreen(4);
            return;
        }
        let heart = document.createElement('div');
        heart.classList.add('falling-heart');
        heart.innerHTML='❤';
        heart.style.left=Math.random()*90+'%';
        heart.onclick=()=>{ heart.remove(); heartsCount++; }
        gameArea.appendChild(heart);
        setTimeout(()=>{heart.remove()},4000);
    },700);
}

// Confetti
function createConfetti(){
    for(let i=0;i<50;i++){
        const confetti = document.createElement('div');
        confetti.classList.add('confetti-piece');
        confetti.style.left = Math.random()*window.innerWidth+'px';
        confetti.style.background = `hsl(${Math.random()*360},100%,70%)`;
        document.body.appendChild(confetti);
        setTimeout(()=>{confetti.remove();},3000);
    }
}
</script>
</body>
</html>
