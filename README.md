<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>فرار از زندان</title>
<style>
  * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
  body {
    font-family: Tahoma, sans-serif;
    background: #0a0a0f;
    color: #e0e0e0;
    min-height: 100vh;
    margin: 0;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .box {
    background: linear-gradient(145deg, #1a1a24, #12121a);
    border: 1px solid #2a2a3a;
    border-radius: 24px;
    padding: 22px;
    max-width: 520px;
    width: 95%;
    box-shadow: 0 30px 70px rgba(0,0,0,0.8), inset 0 1px 0 rgba(255,255,255,0.05);
    text-align: center;
  }
  h2 {
    font-size: 24px;
    margin: 0 0 15px;
    background: linear-gradient(90deg,#ff6b6b,#ffd93d,#6bcB77);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: 1px;
  }
  input[type="password"] {
    padding: 14px;
    border-radius: 12px;
    border: 2px solid #333;
    font-size: 16px;
    width: 85%;
    outline: none;
    text-align: center;
    background: #0d0d14;
    color: #fff;
    font-family: Tahoma;
  }
  input:focus { border-color: #ffd93d; }
  button {
    margin-top: 15px;
    padding: 13px 32px;
    font-size: 16px;
    border-radius: 12px;
    border: none;
    background: linear-gradient(90deg,#ff6b6b,#ff8e53);
    color: #fff;
    cursor: pointer;
    font-weight: bold;
    box-shadow: 0 6px 20px rgba(255,107,107,0.4);
    transition: 0.2s;
    font-family: Tahoma;
  }
  button:hover { transform: translateY(-2px); box-shadow: 0 10px 25px rgba(255,107,107,0.6); }
  #game { display: none; }
  .hud {
    display: flex; justify-content: space-between; align-items: center;
    font-size: 14px; margin-bottom: 10px; color: #aaa;
  }
  .hud b { color: #ffd93d; font-size: 16px; }
  #canvasWrap {
    position: relative;
    border-radius: 16px;
    overflow: hidden;
    border: 2px solid #2a2a3a;
    box-shadow: inset 0 0 40px rgba(0,0,0,0.8);
  }
  canvas { display: block; width: 100%; height: auto; background: #0d0d14; }
  .controls {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-top: 12px;
  }
  .controls button {
    margin: 0;
    padding: 16px 0;
    font-size: 20px;
    background: #1e1e2a;
    box-shadow: 0 4px 10px rgba(0,0,0,0.5);
    border: 1px solid #2f2f40;
  }
  .controls button:active { background: #2a2a3a; transform: scale(0.95); }
  .empty { visibility: hidden; }
  .msg {
    min-height: 20px; font-size: 14px; margin-top: 8px; font-weight: bold;
  }
  .win { color: #6bcB77; }
  .lose { color: #ff6b6b; }
  #msgErr { color: #ff6b6b; min-height: 20px; font-size: 14px; }
</style>
</head>
<body>

<div class="box" id="login">
  <h2>🔐 ورود به زندان</h2>
  <input type="password" id="pass" placeholder="رمز را وارد کنید...">
  <br>
  <button onclick="check()">ورود</button>
  <p id="msgErr"></p>
</div>

<div class="box" id="game">
  <h2>🚔 فرار از زندان 🏃</h2>
  <div class="hud">
    <span>مرحله: <b id="level">1</b></span>
    <span>کلید: <b id="keys">0</b>/<b id="totalKeys">3</b></span>
    <span>زمان: <b id="time">0</b></span>
  </div>
  <div id="canvasWrap">
    <canvas id="cv" width="480" height="480"></canvas>
  </div>
  <div class="controls">
    <button class="empty"></button>
    <button onclick="move(0,-1)">⬆️</button>
    <button class="empty"></button>
    <button onclick="move(-1,0)">⬅️</button>
    <button onclick="move(0,1)">⬇️</button>
    <button onclick="move(1,0)">➡️</button>
  </div>
  <button onclick="startLevel()">🔄 شروع مجدد مرحله</button>
  <div class="msg" id="msg"></div>
</div>

<script>
const cv = document.getElementById('cv');
const ctx = cv.getContext('2d');
const TILE = 32;
let COLS, ROWS;
let grid, player, guards, keys, exit, level = 1, startTime, gameRunning = false;
let audioCtx;

function check() {
  if (document.getElementById("pass").value === "Parham") {
    document.getElementById("login").style.display = "none";
    document.getElementById("game").style.display = "block";
    startLevel();
  } else {
    document.getElementById("msgErr").innerText = "❌ رمز اشتباهه!";
  }
}

function playTone(freq, dur=0.1, type='sine') {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = type;
    o.frequency.value = freq;
    g.gain.setValueAtTime(0.1, audioCtx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
    o.connect(g); g.connect(audioCtx.destination);
    o.start(); o.stop(audioCtx.currentTime + dur);
  } catch(e) {}
}

const LEVELS = [
  {
    map: [
      "################",
      "#P...#....#....#",
      "#.##.#.##.#.##.#",
      "#.#..#.#..#..#.#",
      "#.#.##.#.##.##.#",
      "#...#....#....#",
      "###.##.###.###",
      "#K...#....#...#",
      "#.##.#.##.#.#.#",
      "#....#.#..#.#.#",
      "####.#.#.##.#.#",
      "#....#.#....#.#",
      "#.##.#.######.#",
      "#....#........#",
      "################"
    ].map(r => r.padEnd(16, '#')),
    guards: [{x:7,y:3,dx:1,dy:0}, {x:4,y:10,dx:0,dy:1}]
  },
  {
    map: [
      "################",
      "#P..#.....K#...#",
      "#.#.#.###.#.#.##",
      "#.#...#...#.#..#",
      "#.###.#.###.##.#",
      "#.....#.....#..#",
      "###.#.#.###.#.##",
      "#K..#.#...#.#..#",
      "#.###.#.#.#.##.#",
      "#.....#.#.#....#",
      "####.###.#.####",
      "#........#....#",
      "#.######.####.#",
      "#......E......#",
      "################"
    ].map(r => r.padEnd(16, '#')),
    guards: [{x:6,y:2,dx:1,dy:0}, {x:10,y:6,dx:0,dy:1}, {x:3,y:9,dx:1,dy:0}]
  },
  {
    map: [
      "################",
      "#P.....#.....#K#",
      "#.####.#.###.#.#",
      "#....#.#...#.#.#",
      "####.#.###.#.#.#",
      "#K...#.....#...#",
      "#.##.###.#####.#",
      "#.#....#.....#.#",
      "#.#.##.#.###.#.#",
      "#...#..#...#...#",
      "###.#.###.##.###",
      "#...#.....#....#",
      "#.###.###.#.##.#",
      "#.....E....#...#",
      "################"
    ].map(r => r.padEnd(16, '#')),
    guards: [{x:5,y:2,dx:1,dy:0}, {x:10,y:4,dx:0,dy:1}, {x:7,y:8,dx:1,dy:0}, {x:12,y:11,dx:0,dy:1}]
  }
];

function loadLevel(lv) {
  const cfg = LEVELS[Math.min(lv-1, LEVELS.length-1)];
  grid = cfg.map.map(r => r.split(''));
  ROWS = grid.length; COLS = grid[0].length;
  cv.width = COLS * TILE;
  cv.height = ROWS * TILE;
  keys = [];
  guards = [];
  player = null;
  exit = null;

  for (let y=0; y<ROWS; y++) {
    for (let x=0; x<COLS; x++) {
      const c = grid[y][x];
      if (c === 'P') { player = {x, y}; grid[y][x] = '.'; }
      else if (c === 'K') { keys.push({x, y, got: false}); grid[y][x] = '.'; }
      else if (c === 'E') { exit = {x, y}; grid[y][x] = '.'; }
    }
  }
  guards = cfg.guards.map(g => ({...g}));

  document.getElementById('level').innerText = lv;
  document.getElementById('totalKeys').innerText = keys.length;
  document.getElementById('keys').innerText = 0;
  document.getElementById('time').innerText = 0;
  document.getElementById('msg').innerText = '';
  document.getElementById('msg').className = 'msg';

  startTime = Date.now();
  gameRunning = true;
  loop();
}

function startLevel() {
  loadLevel(level);
}

function move(dx, dy) {
  if (!gameRunning) return;
  const nx = player.x + dx, ny = player.y + dy;
  if (grid[ny] && grid[ny][nx] !== '#') {
    player.x = nx; player.y = ny;
    playTone(300, 0.05, 'square');
    // جمع کردن کلید
    keys.forEach(k => {
      if (!k.got && k.x === nx && k.y === ny) {
        k.got = true;
        playTone(880, 0.15, 'triangle');
        document.getElementById('keys').innerText = keys.filter(k=>k.got).length;
      }
    });
    // رسیدن به خروجی
    if (exit && exit.x === nx && exit.y === ny) {
      if (keys.every(k => k.got)) {
        win();
      } else {
        document.getElementById('msg').innerText = "🔒 اول همه کلیدها رو جمع کن!";
        document.getElementById('msg').className = 'msg lose';
      }
    }
  }
}

document.addEventListener('keydown', e => {
  if (!gameRunning) return;
  if (e.key === 'ArrowUp') move(0,-1);
  if (e.key === 'ArrowDown') move(0,1);
  if (e.key === 'ArrowLeft') move(-1,0);
  if (e.key === 'ArrowRight') move(1,0);
});

function updateGuards() {
  guards.forEach(g => {
    const nx = g.x + g.dx, ny = g.y + g.dy;
    if (grid[ny] && grid[ny][nx] !== '#') {
      g.x = nx; g.y = ny;
    } else {
      g.dx *= -1; g.dy *= -1;
    }
    if (g.x === player.x && g.y === player.y) {
      gameRunning = false;
      playTone(150, 0.4, 'sawtooth');
      document.getElementById('msg').innerText = "🚨 نگهبان گرفتت! دوباره تلاش کن";
      document.getElementById('msg').className = 'msg lose';
    }
  });
}

function win() {
  gameRunning = false;
  playTone(523, 0.15); setTimeout(()=>playTone(659,0.15),150); setTimeout(()=>playTone(784,0.3),300);
  level++;
  if (level > LEVELS.length) {
    document.getElementById('msg').innerText = "🎉 تبریک! از زندان فرار کردی!";
    document.getElementById('msg').className = 'msg win';
    level = 1;
  } else {
    document.getElementById('msg').innerText = "✅ مرحله بعد...";
    document.getElementById('msg').className = 'msg win';
    setTimeout(startLevel, 1000);
  }
}

function draw() {
  ctx.fillStyle = '#0d0d14';
  ctx.fillRect(0, 0, cv.width, cv.height);

  // کف
  for (let y=0; y<ROWS; y++) {
    for (let x=0; x<COLS; x++) {
      if (grid[y][x] === '#') {
        ctx.fillStyle = '#1e1e2a';
        ctx.fillRect(x*TILE, y*TILE, TILE, TILE);
        ctx.strokeStyle = '#2a2a3a';
        ctx.strokeRect(x*TILE+1, y*TILE+1, TILE-2, TILE-2);
      } else {
        ctx.fillStyle = (x+y)%2===0 ? '#14141c' : '#12121a';
        ctx.fillRect(x*TILE, y*TILE, TILE, TILE);
      }
    }
  }

  // خروجی
  if (exit) {
    ctx.fillStyle = '#6bcB77';
    ctx.fillRect(exit.x*TILE+4, exit.y*TILE+4, TILE-8, TILE-8);
    ctx.fillStyle = '#fff';
    ctx.font = '16px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('🚪', exit.x*TILE+TILE/2, exit.y*TILE+TILE/2+6);
  }

  // کلیدها
  keys.forEach(k => {
    if (!k.got) {
      ctx.font = '20px Tahoma';
      ctx.textAlign = 'center';
      ctx.fillText('🔑', k.x*TILE+TILE/2, k.y*TILE+TILE/2+7);
    }
  });

  // نگهبان‌ها
  guards.forEach(g => {
    ctx.beginPath();
    ctx.arc(g.x*TILE+TILE/2, g.y*TILE+TILE/2, TILE/3, 0, Math.PI*2);
    ctx.fillStyle = '#ff6b6b';
    ctx.shadowColor = '#ff6b6b';
    ctx.shadowBlur = 15;
    ctx.fill();
    ctx.shadowBlur = 0;
    ctx.font = '18px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('👮', g.x*TILE+TILE/2, g.y*TILE+TILE/2+6);
  });

  // بازیکن
  if (player) {
    ctx.font = '26px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('🏃', player.x*TILE+TILE/2, player.y*TILE+TILE/2+8);
  }
}

let guardTimer = 0;
function loop() {
  if (!gameRunning) { draw(); return; }
  draw();
  guardTimer++;
  if (guardTimer % 25 === 0) updateGuards();
  document.getElementById('time').innerText = Math.floor((Date.now()-startTime)/1000);
  requestAnimationFrame(loop);
}

draw();
</script>
</body>
</html>
