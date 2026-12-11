
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>CRYPTO KING 👑</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#090b10;color:white;font-family:Arial,sans-serif}
header{padding:22px;text-align:center;background:#151515;border-bottom:2px solid #d9aa38}
h1{color:#e7b941;letter-spacing:2px}
.hero{text-align:center;padding:65px 20px}
.hero h2{font-size:38px}
.gold{color:#e7b941}
button{background:#e7b941;color:#111;border:0;padding:13px 22px;border-radius:8px;font-weight:bold}
.container{max-width:850px;margin:auto;padding:20px}
.card{background:#171c25;padding:20px;border-radius:12px;margin:14px 0;border:1px solid #393124}
.price{color:#e7b941;font-size:22px;font-weight:bold}
footer{text-align:center;color:#aaa;padding:30px}
</style>
</head>
<body>
<header>
<h1>👑 CRYPTO KING</h1>
<p>YOUR CRYPTO WORLD</p>
</header>

<div class="hero">
<p class="gold">WELCOME TO CRYPTO KING</p>
<h2>Rule The Crypto <span class="gold">World</span></h2>
<p>Live cryptocurrency prices and crypto education in one place.</p>
<button onclick="document.getElementById('market').scrollIntoView()">Explore Market</button>
</div>

<div class="container" id="market">
<h2 class="gold">📊 Live Crypto Prices</h2>
<div id="prices">Loading prices...</div>

<h2 class="gold">📚 Learn Crypto</h2>
<div class="card">
<h3>₿ What is Bitcoin?</h3>
<p>Bitcoin is a decentralized digital currency that works on blockchain technology.</p>
</div>
<div class="card">
<h3>⛓️ What is Blockchain?</h3>
<p>Blockchain is a digital record system that stores transactions securely.</p>
</div>
<div class="card">
<h3>🛡️ Crypto Safety</h3>
<p>Never share your wallet password or recovery phrase with anyone.</p>
</div>
</div>

<footer>
<p>© 2026 CRYPTO KING 👑</p>
<p>Educational information only. Not financial advice.</p>
</footer>

<script>
async function getPrices(){
const box=document.getElementById("prices");
try{
const response=await fetch("https://api.coingecko.com/api/v3/simple/price?ids=bitcoin,ethereum,solana&vs_currencies=usd&include_24hr_change=true");
if(!response.ok)throw new Error("Price service unavailable");
const data=await response.json();
const coins=[["Bitcoin","bitcoin"],["Ethereum","ethereum"],["Solana","solana"]];
box.innerHTML=coins.map(([name,id])=>{
const c=data[id];
const change=c.usd_24h_change;
return `<div class="card"><h3>${name}</h3>
<div class="price">$${c.usd.toLocaleString("en-US")}</div>
<p>24h change: ${change>=0?"+":""}${change.toFixed(2)}%</p></div>`;
}).join("");
}catch(e){
box.innerHTML='<div class="card">Prices temporarily unavailable. Please try again later.</div>';
}
}
getPrices();
setInterval(getPrices,60000);
</script>
</body>
</html>
