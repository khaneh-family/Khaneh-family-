<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<title>بازی ماشین</title>
<style>
  * { box-sizing: border-box; user-select: none; }
  body {
    font-family: Tahoma, sans-serif;
    background: linear-gradient(135deg, #0f0c29, #302b63, #24243e);
    color: #fff;
    min-height: 100vh;
    margin: 0;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .box {
    background: rgba(255,255,255,0.08);
    backdrop-filter: blur(20px);
    border: 1px solid rgba(255,255,255,0.2);
    border-radius: 30px;
    padding: 25px;
    max-width: 500px;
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
  #road {
    position: relative;
    width: 100%;
    height: 420px;
    background: #2b2b2b;
    border-radius: 20px;
    overflow: hidden;
    border: 2px solid rgba(255,255,255,0.15);
    background-image: linear-gradient(to bottom, #333 50%, #2b2b2b 50%);
    background-size: 100% 40px;
  }
  #road::before, #road::after {
    content: "";
    position: absolute;
    top: 0; bottom: 0;
    width: 6px;
    background: repeating-linear-gradient(to bottom, #fff 0 20px, transparent 20px 40px);
  }
  #road::before { left: 20px; }
  #road::after { right: 20px; }
  .car {
    position: absolute;
    font-size: 42px;
    width: 50px;
    text-align: center;
    transition: left 0.1s;
  }
  #player {
    bottom: 10px;
    font-size: 46px;
    z-index: 5;
    filter: drop-shadow(0 0 10px #00c6ff);
  }
  .enemy {
    top: -50px;
    animation: moveDown linear forwards;
  }
  @keyframes moveDown {
    from { transform: translateY(0); }
    to { transform: translateY(500px); }
  }
  .controls {
    display: flex;
    justify-content: space-between;
    margin-top: 12px;
    gap: 10px;
  }
  .controls button {
    flex: 1;
    margin-top: 0;
    padding: 18px;
    font-size: 22px;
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
  <h2>🚗 مسابقه در جاده 🏁</h2>
  <div class="stats">
    <span>امتیاز: <span id="score">0</span></span>
    <span>🏆 رکورد: <span id="best">0</span></span>
  </div>
  <div id="road">
    <div class="car" id="player">🚗</div>
  </div>
  <div class="controls">
    <button onclick="move(-1)">⬅️ چپ</button>
    <button onclick="move(1)">راست ➡️</button>
  </div>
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

let score = 0, running = false, spawner, scoreTimer;
let playerX = 180;
const roadWidth = 380;
let audioCtx;

function loadBest() {
  document.getElementById("best").innerText = localStorage.getItem("carBest") || 0;
}

function startGame() {
  clearInterval(spawner);
  clearInterval(scoreTimer);
  document.getElementById("road").querySelectorAll(".enemy").forEach(e => e.remove());
  score = 0; running = true;
  document.getElementById("score").innerText = score;
  playerX = 180;
  updatePlayer();

  spawner = setInterval(spawnEnemy, 900);
  scoreTimer = setInterval(() => {
    if (running) {
      score++;
      document.getElementById("score").innerText = score;
    }
  }, 300);
}

function updatePlayer() {
  const maxX = document.getElementById("road").clientWidth - 55;
  playerX = Math.max(25, Math.min(maxX, playerX));
  document.getElementById("player").style.left = playerX + "px";
}

function move(dir) {
  if (!running) return;
  playerX += dir * 50;
  updatePlayer();
}

function spawnEnemy() {
  if (!running) return;
  const road = document.getElementById("road");
  const e = document.createElement("div");
  e.className = "car enemy";
  const emojis = ["🚙","🚕","🚌","🚎","🏎️"];
  e.innerText = emojis[Math.floor(Math.random()*emojis.length)];
  const maxX = road.clientWidth - 55;
  const x = Math.random() * (maxX - 25) + 25;
  e.style.left = x + "px";
  e.style.animationDuration = (Math.random() * 1 + 1.8) + "s";

  const checkCollision = setInterval(() => {
    if (!running) { clearInterval(checkCollision); return; }
    const pRect = document.getElementById("player").getBoundingClientRect();
    const eRect = e.getBoundingClientRect();
    if (pRect.left < eRect.right - 10 && pRect.right > eRect.left + 10 &&
        pRect.top < eRect.bottom - 10 && pRect.bottom > eRect.top + 10) {
      running = false;
      clearInterval(checkCollision);
      clearInterval(spawner);
      clearInterval(scoreTimer);
      const best = Math.max(score, parseInt(localStorage.getItem("carBest")||0));
      localStorage.setItem("carBest", best);
      document.getElementById("best").innerText = best;
      e.remove();
      setTimeout(() => {
        document.getElementById("road").insertAdjacentHTML("beforeend",
          "<div style='position:absolute;top:35%;width:100%;text-align:center;font-size:22px;color:#ff6b6b;font-weight:bold;'>💥 تصادف کردی!<br>امتیاز: " + score + "</div>");
      }, 100);
    }
  }, 50);

  e.addEventListener("animationend", () => {
    clearInterval(checkCollision);
    e.remove();
  });
  road.appendChild(e);
}
</script>
</body>
</html>
