<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>بازی سیب‌ها و ستاره‌ها</title>
<style>
  * { box-sizing: border-box; user-select: none; }
  body {
    font-family: Tahoma, sans-serif;
    background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
    background-size: 400% 400%;
    animation: bgMove 12s ease infinite;
    color: #fff;
    min-height: 100vh;
    margin: 0;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  @keyframes bgMove {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
  }
  .box {
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 30px;
    padding: 25px;
    max-width: 550px;
    width: 95%;
    box-shadow: 0 25px 60px rgba(0,0,0,0.5);
    text-align: center;
  }
  h2 {
    background: linear-gradient(90deg,#00c6ff,#0072ff,#ff7eb3);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    font-size: 28px;
  }
  input[type="password"] {
    padding: 14px;
    border-radius: 15px;
    border: 2px solid rgba(255,255,255,0.3);
    font-size: 16px;
    width: 80%;
    outline: none;
    text-align: center;
    background: rgba(255,255,255,0.1);
    color: #fff;
    font-family: Tahoma;
  }
  input::placeholder { color: #aaa; }
  button {
    margin-top: 15px;
    padding: 12px 30px;
    font-size: 16px;
    border-radius: 15px;
    border: none;
    background: linear-gradient(90deg,#00c6ff,#0072ff);
    color: white;
    cursor: pointer;
    font-weight: bold;
    box-shadow: 0 8px 25px rgba(0,198,255,0.5);
    transition: 0.2s;
  }
  button:hover { transform: translateY(-3px) scale(1.05); }
  #game { display: none; }
  .stats {
    display: flex;
    justify-content: space-between;
    font-size: 16px;
    font-weight: bold;
    margin-bottom: 10px;
    color: #00c6ff;
  }
  #playground {
    position: relative;
    width: 100%;
    height: 400px;
    background: radial-gradient(circle at 50% 120%, rgba(0,198,255,0.15), rgba(0,0,0,0.3));
    border-radius: 20px;
    overflow: hidden;
    border: 2px solid rgba(255,255,255,0.15);
  }
  .item {
    position: absolute;
    cursor: pointer;
    font-size: 35px;
    animation: fall linear forwards;
    filter: drop-shadow(0 0 10px rgba(255,255,255,0.4));
  }
  .item:active { transform: scale(0.8); }
  @keyframes fall {
    from { transform: translateY(-80px) rotate(0deg); }
    to { transform: translateY(480px) rotate(360deg); }
  }
  .star {
    filter: drop-shadow(0 0 15px gold);
    animation: fall linear forwards, glow 1s infinite alternate;
  }
  @keyframes glow {
    from { filter: drop-shadow(0 0 8px gold); }
    to { filter: drop-shadow(0 0 20px #ffd700); }
  }
  .pop {
    position: absolute;
    font-size: 40px;
    pointer-events: none;
    animation: popAnim 0.4s ease-out forwards;
  }
  @keyframes popAnim {
    from { transform: scale(1); opacity: 1; }
    to { transform: scale(2.5); opacity: 0; }
  }
  #msgErr { color: #ff6b6b; min-height: 20px; font-size: 15px; }
</style>
</head>
<body>

<div class="box" id="login">
  <h2>🔐 رمز ورود</h2>
  <input type="password" id="pass" placeholder="رمزت رو وارد کن...">
  <br>
  <button onclick="check()">ورود</button>
  <p id="msgErr"></p>
</div>

<div class="box" id="game">
  <h2>🍎 سیب‌ها و ستاره‌ها ⭐</h2>
  <div class="stats">
    <span>امتیاز: <span id="score">0</span></span>
    <span>🏆 رکورد: <span id="best">0</span></span>
    <span>⏱ زمان: <span id="time">30</span></span>
  </div>
  <div id="playground"></div>
  <button onclick="startGame()">🔄 شروع دوباره</button>
</div>

<script>
function check() {
  if (document.getElementById("pass").value === "Parham") {
    document.getElementById("login").style.display = "none";
    document.getElementById("game").style.display = "block";
    loadBest();
    startGame();
  } else {
    document.getElementById("msgErr").innerText = "❌ رمز اشتباهه!";
  }
}

let score = 0, time = 30, timer, spawner, spawnSpeed = 550;
let audioCtx;

function playSound(freq) {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = 'sine';
    o.frequency.setValueAtTime(freq, audioCtx.currentTime);
    o.frequency.exponentialRampToValueAtTime(freq/2, audioCtx.currentTime + 0.15);
    g.gain.setValueAtTime(0.15, audioCtx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + 0.15);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(); o.stop(audioCtx.currentTime + 0.15);
  } catch(e) {}
}

function loadBest() {
  document.getElementById("best").innerText = localStorage.getItem("fruitBest") || 0;
}

function startGame() {
  clearInterval(timer);
  clearInterval(spawner);
  score = 0; time = 30; spawnSpeed = 550;
  document.getElementById("score").innerText = score;
  document.getElementById("time").innerText = time;
  document.getElementById("playground").innerHTML = "";

  spawner = setInterval(spawnItem, spawnSpeed);

  timer = setInterval(() => {
    time--;
    document.getElementById("time").innerText = time;
    if (time <= 0) endGame();
  }, 1000);
}

function endGame() {
  clearInterval(timer); clearInterval(spawner);
  const best = Math.max(score, parseInt(localStorage.getItem("fruitBest")||0));
  localStorage.setItem("fruitBest", best);
  document.getElementById("best").innerText = best;
  document.getElementById("playground").innerHTML =
    "<div style='position:absolute;top:35%;width:100%;text-align:center;font-size:24px;color:#00c6ff;font-weight:bold;'>🎉 بازی تموم شد!<br>امتیازت: " + score + "</div>";
}

function spawnItem() {
  const pg = document.getElementById("playground");
  const el = document.createElement("div");
  el.className = "item";
  el.style.left = Math.random() * (pg.clientWidth - 50) + "px";
  el.style.animationDuration = (Math.random() * 1.5 + 2) + "s";

  const isStar = Math.random() < 0.2;
  if (isStar) {
    el.innerText = "⭐";
    el.classList.add("star");
    el.dataset.points = 5;
  } else {
    const fruits = ["🍎","🍊","🍇","🍓","🍉","🍌","🍒"];
    el.innerText = fruits[Math.floor(Math.random()*fruits.length)];
    el.dataset.points = 1;
  }

  el.onclick = () => {
    const pts = parseInt(el.dataset.points);
    score += pts;
    document.getElementById("score").innerText = score;
    playSound(pts === 5 ? 1200 : 700);
    createPop(el, pg);
    el.remove();
  };

  el.addEventListener("animationend", () => el.remove());
  pg.appendChild(el);
}

function createPop(el, parent) {
  const p = document.createElement("div");
  p.className = "pop";
  p.innerText = el.innerText;
  p.style.left = el.style.left;
  p.style.top = (el.offsetTop) + "px";
  parent.appendChild(p);
  setTimeout(() => p.remove(), 400);
}
</script>
</body>
</html>
