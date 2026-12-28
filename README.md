<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>فرار از زندان — نسخه نئون</title>
<style>
  * { box-sizing: border-box; user-select: none; -webkit-tap-highlight-color: transparent; }
  body {
    font-family: Tahoma, sans-serif;
    background: #05050a;
    color: #e0e0e0;
    min-height: 100vh;
    margin: 0;
    display: flex; align-items: center; justify-content: center;
    overflow: hidden;
  }
  .box {
    background: linear-gradient(160deg, #12121c, #0a0a12);
    border: 1px solid #222236;
    border-radius: 26px;
    padding: 20px;
    max-width: 560px;
    width: 96%;
    box-shadow: 0 40px 90px rgba(0,0,0,0.9), inset 0 1px 0 rgba(255,255,255,0.06), 0 0 60px rgba(60,100,255,0.08);
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  .box::before {
    content: "";
    position: absolute;
    top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: conic-gradient(from 0deg, transparent, rgba(0,200,255,0.06), transparent, rgba(255,0,200,0.06), transparent);
    animation: rotate 12s linear infinite;
    pointer-events: none;
  }
  @keyframes rotate { to { transform: rotate(360deg); } }
  h2 {
    font-size: 24px;
    margin: 0 0 15px;
    background: linear-gradient(90deg,#00e5ff,#7b61ff,#ff61e5);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    letter-spacing: 1px;
    position: relative; z-index: 2;
  }
  input[type="password"] {
    padding: 14px;
    border-radius: 14px;
    border: 2px solid #2a2a40;
    font-size: 16px;
    width: 85%;
    outline: none;
    text-align: center;
    background: #0a0a12;
    color: #fff;
    font-family: Tahoma;
    position: relative; z-index: 2;
    box-shadow: inset 0 0 20px rgba(0,0,0,0.8);
  }
  input:focus { border-color: #00e5ff; box-shadow: 0 0 20px rgba(0,229,255,0.4), inset 0 0 20px rgba(0,0,0,0.8); }
  button {
    margin-top: 15px;
    padding: 13px 32px;
    font-size: 16px;
    border-radius: 14px;
    border: none;
    background: linear-gradient(90deg,#00e5ff,#7b61ff);
    color: #fff;
    cursor: pointer;
    font-weight: bold;
    box-shadow: 0 8px 25px rgba(0,229,255,0.4);
    transition: 0.2s;
    font-family: Tahoma;
    position: relative; z-index: 2;
  }
  button:hover { transform: translateY(-2px); box-shadow: 0 12px 35px rgba(0,229,255,0.6); }
  #game { display: none; }
  .hud {
    display: flex; justify-content: space-between; align-items: center;
    font-size: 13px; margin-bottom: 10px; color: #8a8aa0;
    position: relative; z-index: 2;
  }
  .hud b { color: #00e5ff; font-size: 16px; text-shadow: 0 0 10px rgba(0,229,255,0.6); }
  #canvasWrap {
    position: relative;
    border-radius: 18px;
    overflow: hidden;
    border: 1px solid #222236;
    box-shadow: inset 0 0 60px rgba(0,0,0,0.9), 0 0 40px rgba(0,229,255,0.1);
    z-index: 2;
  }
  canvas { display: block; width: 100%; height: auto; background: #05050a; }
  .controls {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-top: 12px;
    position: relative; z-index: 2;
  }
  .controls button {
    margin: 0;
    padding: 16px 0;
    font-size: 20px;
    background: #141420;
    border: 1px solid #2a2a40;
    box-shadow: 0 4px 12px rgba(0,0,0,0.6);
  }
  .controls button:active { background: #1e1e30; transform: scale(0.94); }
  .empty { visibility: hidden; }
  .msg { min-height: 22px; font-size: 14px; margin-top: 10px; font-weight: bold; position: relative; z-index: 2; }
  .win { color: #6bcB77; text-shadow: 0 0 15px rgba(107,203,119,0.6); }
  .lose { color: #ff6b6b; text-shadow: 0 0 15px rgba(255,107,107,0.6); }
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
  <h2>🚔 فرار از زندان — نئون</h2>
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
let particles = [], shake = 0, audioCtx;

function check() {
  if (document.getElementById("pass").value === "Parham") {
    document.getElementById("login").style.display = "none";
    document.getElementById("game").style.display = "block";
    startLevel();
  } else {
    document.getElementById("msgErr").innerText = "❌ رمز اشتباهه!";
  }
}

function playTone(freq, dur=0.1, type='sine', vol=0.1) {
  try {
    audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
    const o = audioCtx.createOscillator();
    const g = audioCtx.createGain();
    o.type = type; o.frequency.value = freq;
    g.gain.setValueAtTime(vol, audioCtx.currentTime);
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
  keys = []; guards = []; player = null; exit = null; particles = [];
  shake = 0;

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

function startLevel() { loadLevel(level); }

function move(dx, dy) {
  if (!gameRunning) return;
  const nx = player.x + dx, ny = player.y + dy;
  if (grid[ny] && grid[ny][nx] !== '#') {
    player.x = nx; player.y = ny;
    playTone(300, 0.04, 'square', 0.06);
    spawnParticles(nx*TILE+TILE/2, ny*TILE+TILE/2, '#00e5ff', 5);

    keys.forEach(k => {
      if (!k.got && k.x === nx && k.y === ny) {
        k.got = true;
        playTone(880, 0.15, 'triangle', 0.12);
        spawnParticles(nx*TILE+TILE/2, ny*TILE+TILE/2, '#ffd93d', 15);
        document.getElementById('keys').innerText = keys.filter(k=>k.got).length;
      }
    });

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
    if (grid[ny] && grid[ny][nx] !== '#') { g.x = nx; g.y = ny; }
    else { g.dx *= -1; g.dy *= -1; }

    if (g.x === player.x && g.y === player.y) {
      gameRunning = false;
      shake = 15;
      playTone(150, 0.5, 'sawtooth', 0.15);
      spawnParticles(player.x*TILE+TILE/2, player.y*TILE+TILE/2, '#ff6b6b', 30);
      document.getElementById('msg').innerText = "🚨 نگهبان گرفتت! دوباره تلاش کن";
      document.getElementById('msg').className = 'msg lose';
    }
  });
}

function win() {
  gameRunning = false;
  playTone(523, 0.15); setTimeout(()=>playTone(659,0.15),150); setTimeout(()=>playTone(784,0.35),300);
  spawnParticles(player.x*TILE+TILE/2, player.y*TILE+TILE/2, '#6bcB77', 25);
  level++;
  if (level > LEVELS.length) {
    document.getElementById('msg').innerText = "🎉 تبریک! از زندان فرار کردی!";
    document.getElementById('msg').className = 'msg win';
    level = 1;
  } else {
    document.getElementById('msg').innerText = "✅ مرحله بعد...";
    document.getElementById('msg').className = 'msg win';
    setTimeout(startLevel, 1200);
  }
}

function spawnParticles(x, y, color, count) {
  for (let i=0; i<count; i++) {
    particles.push({
      x, y,
      vx: (Math.random()-0.5)*3,
      vy: (Math.random()-0.5)*3,
      life: 1,
      color
    });
  }
}

function draw() {
  ctx.save();
  if (shake > 0) {
    ctx.translate((Math.random()-0.5)*shake, (Math.random()-0.5)*shake);
    shake *= 0.9;
    if (shake < 0.5) shake = 0;
  }

  ctx.fillStyle = '#05050a';
  ctx.fillRect(-20, -20, cv.width+40, cv.height+40);

  // دیوارها و کف
  for (let y=0; y<ROWS; y++) {
    for (let x=0; x<COLS; x++) {
      if (grid[y][x] === '#') {
        ctx.fillStyle = '#141422';
        ctx.fillRect(x*TILE, y*TILE, TILE, TILE);
        ctx.strokeStyle = '#2a2a45';
        ctx.lineWidth = 1;
        ctx.strokeRect(x*TILE+1, y*TILE+1, TILE-2, TILE-2);
        ctx.fillStyle = 'rgba(0,229,255,0.04)';
        ctx.fillRect(x*TILE+2, y*TILE+2, TILE-4, 2);
      } else {
        ctx.fillStyle = (x+y)%2===0 ? '#0c0c14' : '#0a0a10';
        ctx.fillRect(x*TILE, y*TILE, TILE, TILE);
      }
    }
  }

  // خروجی نئونی
  if (exit) {
    const ex = exit.x*TILE, ey = exit.y*TILE;
    ctx.shadowColor = '#6bcB77';
    ctx.shadowBlur = 20;
    ctx.fillStyle = '#6bcB77';
    ctx.fillRect(ex+6, ey+6, TILE-12, TILE-12);
    ctx.shadowBlur = 0;
    ctx.fillStyle = '#05050a';
    ctx.font = '16px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('🚪', ex+TILE/2, ey+TILE/2+6);
  }

  // کلیدها با نور
  keys.forEach(k => {
    if (!k.got) {
      const t = Date.now()/300;
      const scale = 1 + Math.sin(t)*0.1;
      ctx.save();
      ctx.translate(k.x*TILE+TILE/2, k.y*TILE+TILE/2);
      ctx.scale(scale, scale);
      ctx.shadowColor = '#ffd93d';
      ctx.shadowBlur = 15;
      ctx.font = '20px Tahoma';
      ctx.textAlign = 'center';
      ctx.fillText('🔑', 0, 7);
      ctx.restore();
    }
  });

  // نگهبان‌ها با چراغ قوه
  guards.forEach(g => {
    const gx = g.x*TILE+TILE/2, gy = g.y*TILE+TILE/2;
    const angle = Math.atan2(g.dy, g.dx);
    const grad = ctx.createRadialGradient(gx, gy, 0, gx + Math.cos(angle)*40, gy + Math.sin(angle)*40, 70);
    grad.addColorStop(0, 'rgba(255,107,107,0.35)');
    grad.addColorStop(1, 'rgba(255,107,107,0)');
    ctx.fillStyle = grad;
    ctx.beginPath();
    ctx.arc(gx, gy, 70, 0, Math.PI*2);
    ctx.fill();

    ctx.beginPath();
    ctx.arc(gx, gy, TILE/2.5, 0, Math.PI*2);
    ctx.fillStyle = '#ff6b6b';
    ctx.shadowColor = '#ff6b6b';
    ctx.shadowBlur = 20;
    ctx.fill();
    ctx.shadowBlur = 0;
    ctx.font = '18px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('👮', gx, gy+6);
  });

  // بازیکن
  if (player) {
    const px = player.x*TILE+TILE/2, py = player.y*TILE+TILE/2;
    ctx.shadowColor = '#00e5ff';
    ctx.shadowBlur = 25;
    ctx.font = '28px Tahoma';
    ctx.textAlign = 'center';
    ctx.fillText('🏃', px, py+9);
    ctx.shadowBlur = 0;
  }

  // ذرات
  particles.forEach(p => {
    ctx.globalAlpha = p.life;
    ctx.fillStyle = p.color;
    ctx.beginPath();
    ctx.arc(p.x, p.y, 3*p.life, 0, Math.PI*2);
    ctx.fill();
    p.x += p.vx; p.y += p.vy;
    p.life -= 0.03;
  });
  particles = particles.filter(p => p.life > 0);
  ctx.globalAlpha = 1;

  // افکت نور مرکزی
  const grd = ctx.createRadialGradient(cv.width/2, cv.height/2, 50, cv.width/2, cv.height/2, cv.width*0.7);
  grd.addColorStop(0, 'rgba(0,0,0,0)');
  grd.addColorStop(1, 'rgba(0,0,0,0.5)');
  ctx.fillStyle = grd;
  ctx.fillRect(0, 0, cv.width, cv.height);

  ctx.restore();
}

let guardTimer = 0;
function loop() {
  if (!gameRunning) {
    draw();
    // ادامه انیمیشن ذرات
    if (particles.length > 0 || shake > 0) requestAnimationFrame(loop);
    return;
  }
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
