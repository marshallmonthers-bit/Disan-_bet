# Disan-_bet
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DISAN BET</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#101a16;
 color:white;
 font-family:Arial,sans-serif;
}
header{
 background:#1c3026;
 padding:22px 16px;
 text-align:center;
 border-bottom:2px solid #b8ed65;
}
header h1{color:#b8ed65;margin:0}
header p{font-size:12px}
main{padding:18px;max-width:650px;margin:auto}
.balance{
 background:#263d30;
 padding:20px;
 border-radius:12px;
 margin-bottom:20px;
}
.balance strong{color:#b8ed65;font-size:28px}
h2{font-size:18px}
.match{
 background:#20352a;
 padding:16px;
 border-radius:12px;
 margin:12px 0;
}
.teams{
 display:flex;
 justify-content:space-between;
 align-items:center;
 font-weight:bold;
}
button{
 background:#b8ed65;
 color:#102018;
 border:0;
 padding:12px;
 border-radius:7px;
 font-weight:bold;
 margin:5px 2px;
 cursor:pointer;
}
button:disabled{opacity:.5}
footer{
 text-align:center;
 padding:25px;
 color:#b8c9bd;
 font-size:12px;
}
</style>
</head>
<body>
<header>
<h1>DISAN BET</h1>
<p>PREDICT • PLAY • WIN POINTS</p>
</header>
<main>
<div class="balance">
<p>YOUR VIRTUAL BALANCE</p>
<strong id="balance">10,000</strong> points
</div>
<h2>⚽ FOOTBALL MATCHES</h2>
<div id="matches"></div>
<h2>MY PREDICTIONS</h2>
<div id="history">No predictions yet.</div>
</main>
<footer>DISAN BET © 2026 | Virtual points only</footer>
<script>
let points=10000;
const matches=[
 {home:"Arsenal",away:"Chelsea"},
 {home:"Liverpool",away:"Manchester City"},
 {home:"Barcelona",away:"Real Madrid"}
];
function render(){
 document.getElementById("balance").textContent=points.toLocaleString();
 document.getElementById("matches").innerHTML=matches.map((m,i)=>`
 <div class="match">
 <div class="teams">
 <span>${m.home}</span><span>VS</span><span>${m.away}</span>
 </div>
 <p>Choose your prediction:</p>
 ${["Home win","Draw","Away win"].map((v,j)=>
 `<button onclick="pick(${i},'${v}')">${v}</button>`
 ).join("")}
 </div>`).join("");
}
function pick(i,choice){
 const m=matches[i];
 if(points<100){alert("Not enough virtual points.");return;}
 points-=100;
 document.getElementById("history").innerHTML=
 `<p>${m.home} vs ${m.away}: <b>${choice}</b> (100 points used)</p>`+
 document.getElementById("history").innerHTML.replace("No predictions yet.","");
 render();
}
render();
</script>
</body>
</html>
