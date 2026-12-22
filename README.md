<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Muhtarma Ke Liye - Bachaw</title>
<style>
body{margin:0;font-family:sans-serif;background:linear-gradient(#ffdde8,#fff5f8,#ffe6ef);text-align:center;overflow-x:hidden}
.card{background:white;max-width:460px;margin:22px auto;padding:30px;border-radius:32px;box-shadow:0 15px 40px rgba(216,27,96,.22);position:relative;z-index:2}
h1{color:#d81b60;font-size:32px}h2{color:#d81b60;font-size:26px}
p{color:#555;line-height:1.8;font-size:19px}
button{background:#d81b60;color:white;border:none;padding:14px 28px;border-radius:30px;font-size:18px;cursor:pointer;margin:6px}
.btn2{background:white;color:#d81b60;border:2px solid #d81b60}
.hidden{display:none}.bar{height:16px;background:#ffd1dc;border-radius:20px;overflow:hidden}
#fill{height:100%;width:0%;background:#d81b60;transition:.3s}
.heart{font-size:70px;cursor:pointer}.box{background:#fff0f5;padding:20px;border-radius:22px;margin-top:14px;font-size:18px;line-height:1.8}
.big{font-size:24px;font-weight:bold;color:#d81b60}
.ade-name{background:#d81b60;color:white;padding:7px 18px;border-radius:25px;display:inline-block;font-weight:bold;font-size:16px}
.fall{position:fixed;top:-20px;z-index:1;animation:down 4s linear infinite}
@keyframes down{to{transform:translateY(110vh)}}.quiz-btn{display:block;width:100%;margin:8px 0}
</style>
</head>
<body>
<div id="p1" class="card"><span class="ade-name">MUHTARMA 💖</span><h1>Sorry Muhtarma 🥺</h1><p style="font-size:22px">Muhtarma, mujhse galti ho gayi,<br>aur main use theek karna chahta hun.</p><p><b>- Bachaw</b></p><button onclick="show('p2')">Muhtarma, Dil Ki Baat Suno 💌</button></div>
<div id="p2" class="card hidden"><span class="ade-name">MUHTARMA</span><h2>Muhtarma, Mujhe Pata Hai Naraz Hain</h2><p>Muhtarma, maine galti ki aur aap ko bura laga. Iske liye main dil se sorry bolta hun.</p><button class="btn2" onclick="show('p1')">← Back</button><button onclick="show('p3')">Next →</button></div>
<div id="p3" class="card hidden"><span class="ade-name">MUHTARMA</span><h2>Muhtarma, Aap Meri Achhi Dost Hain</h2><p>Muhtarma, dosti me kabhi kabhi ghalat fehmi ho jati hai. Main wada karta hun aage se dhyan rakhunga.</p><button class="btn2" onclick="show('p2')">← Back</button><button onclick="show('p4')">Next →</button></div>
<div id="p4" class="card hidden"><span class="ade-name">MUHTARMA SPECIAL</span><h2>Muhtarma Ki Achhi Aadatain ✨</h2><div class="box" style="text-align:left">🌸 Muhtarma sab ki baat ache se sunti hain<br>🌸 Muhtarma mushkil waqt me saath deti hain<br>🌸 Muhtarma ki baatein dil ko achi lagti hain<br>🌸 Muhtarma jaisi dost kismat se milti hai</div><button class="btn2" onclick="show('p3')">← Back</button><button onclick="show('p5')">Next →</button></div>
<div id="p5" class="card hidden"><span class="ade-name">MUHTARMA</span><h2>Muhtarma, Yaadain 📸</h2><p>Muhtarma, wo achhi baatein, wo hansi wali baatein, sab yaad hai mujhe. Main un yaadon ko kharab nahi karna chahta.</p><button class="btn2" onclick="show('p4')">← Back</button><button onclick="show('p6')">Next →</button></div>
<div id="p6" class="card hidden"><span class="ade-name">MUHTARMA KE LIYE SHAYARI</span><h2>Dosti Wali Shayari 📖</h2><div class="box">"Dosti me doori to aati rehti hai,<br>Phir bhi sachhi dosti dil se nibhayi jati hai,<br>Muhtarma, aap ki dosti meri khushi hai,<br>Is dosti ko hum hamesha nibhayenge."<br><br>- Bachaw</div><button class="btn2" onclick="show('p5')">← Back</button><button onclick="show('p7')">Next →</button></div>
<div id="p7" class="card hidden"><span class="ade-name">MUHTARMA - EK SAWAL</span><h2>Muhtarma, Ek Chhota Sa Sawal 🤔</h2><p>Kya Muhtarma, Bachaw ko maaf kar dengi?</p><button class="quiz-btn" onclick="alert('Sach me? Thank you Muhtarma! 💖')">Haan, Maaf Kar Diya 💖</button><button class="quiz-btn btn2" onclick="alert('Koi baat nahi Muhtarma, main phir se sorry bolta hun 🥺')">Thora Sochungi 🤔</button><button class="quiz-btn" onclick="show('p8')">Aage Chalo →</button><button class="btn2" onclick="show('p6')">← Back</button></div>
<div id="p8" class="card hidden"><span class="ade-name">MUHTARMA KE LIYE LETTER</span><h2>Ek Bara Sa Letter - Muhtarma Ke Liye 💌</h2><p style="background:#fff8dc;padding:20px;border-radius:18px;text-align:left">Muhtarma,<br><br>Mujhe sach me afsos hai. Agar meri wajah se aap ko bura laga to mujhe maaf kar dein. Aap ki dosti mere liye boht qeemti hai.<br><br>Main chahta hun ke sab kuch pehle jaisa theek ho jaye.<br><br>- Aap Ka Dost<br><b>Bachaw</b></p><button class="btn2" onclick="show('p7')">← Back</button><button onclick="show('p9')">Next →</button></div>
<div id="p9" class="card hidden"><span class="ade-name">MUHTARMA SE WADA</span><h2>Muhtarma Se Mera Pakka Wada 🤝</h2><div class="box" style="text-align:left">✅ Muhtarma, aage se pehle soch kar baat karunga<br>✅ Muhtarma, aap ki baat ko ghor se sununga<br>✅ Muhtarma, gussa aaye to bhi izzat se baat karunga<br>✅ Muhtarma, dosti ko kabhi halka nahi loon ga</div><button class="btn2" onclick="show('p8')">← Back</button><button onclick="show('p10')">Next →</button></div>
<div id="p10" class="card hidden"><span class="ade-name">MUHTARMA</span><h2>Muhtarma, 3 Reasons 😊</h2><div class="box" style="text-align:left"><b>1. Muhtarma</b> - Aap boht achhi dost hain<br><br><b>2. Muhtarma</b> - Aap ki baatein dil ko sukoon deti hain<br><br><b>3. Muhtarma</b> - Aap ke baghair dosti adhoori lagti hai</div><button class="btn2" onclick="show('p9')">← Back</button><button onclick="show('p11')">Next →</button></div>
<div id="p11" class="card hidden"><span class="ade-name">MUHTARMA</span><h2>Muhtarma Ka Maafi Meter 💖</h2><p id="perc">0% Muhtarma Ne Maaf Kiya</p><div class="bar"><div id="fill"></div></div><p>Muhtarma, dil pe 5 baar click karein!</p><div class="heart" onclick="forgive()">❤️</div><button class="btn2" onclick="show('p10')">← Back</button><button id="lastBtn" class="hidden" onclick="show('p12')">Next →</button></div>
<div id="p12" class="card hidden"><span class="ade-name">MUHTARMA - DOSTI PAKKI</span><h1>Muhtarma, Dosti Pakki! 🤝✨</h1><p>Thank you Muhtarma, meri baat samajhne ke liye.</p><div class="box"><h3 style="color:#d81b60">🎁 Muhtarma Ke Liye Bara Gift</h3><p class="big">Ek Chai Bachaw Ki Taraf Se - Muhtarma Ke Liye ☕</p><p>🎁 Muhtarma ke liye ek achi si baat-cheet<br>🎁 Muhtarma ke liye ek din No Gussa Day<br>🎁 Muhtarma ke liye ek lambi si hasi wali baat<br>🎁 Muhtarma, jab dil kare baat kar lein, main sununga<br>🎁 Muhtarma ke liye ek pakka wada - Dosti Hamesha</p><p><b>Muhtarma, ab gussa khatam, dosti shuru!</b></p><p>- Bachaw</p></div><button onclick="sharePage()">Muhtarma Ko Share Karo 🔗</button><p id="shareMsg" style="font-size:14px;color:green"></p></div>
<script>
let n=0;function show(id){document.querySelectorAll('.card').forEach(c=>c.classList.add('hidden'));document.getElementById(id).classList.remove('hidden');window.scrollTo(0,0);}
function forgive(){n=n+20;if(n>100)n=100;document.getElementById('fill').style.width=n+'%';document.getElementById('perc').innerText=n+'% Muhtarma Ne Maaf Kiya';if(n==100){document.getElementById('perc').innerText='100% Muhtarma Ne Maaf Kiya! 🎉';document.getElementById('lastBtn').classList.remove('hidden');}}
function sharePage(){if(navigator.share){navigator.share({title:'Sorry Muhtarma',text:'Muhtarma ke liye Bachaw ki taraf se',url:window.location.href});}else{navigator.clipboard.writeText(window.location.href);document.getElementById('shareMsg').innerText='Link copy ho gaya!';}}
for(let i=0;i<22;i++){let s=document.createElement('div');s.className='fall';s.innerText='💖';s.style.left=Math.random()*100+'vw';s.style.fontSize=(12+Math.random()*20)+'px';s.style.animationDelay=(Math.random()*4)+'s';document.body.appendChild(s);}
</script>
</body>
</html>
