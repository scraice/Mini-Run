<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Geometry Dash Mini</title>
  <style>
    body { margin: 0; background: #111; display: flex; align-items: center; justify-content: center; height: 100vh; color: white; font-family: Arial, sans-serif; }
    canvas { border: 3px solid #00ffff; cursor: pointer; }
    .menu, .death-screen, .options-screen { position: absolute; top: 0; left: 0; width: 100%; height: 100%; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; z-index: 10; }
    .menu { background: linear-gradient(#55ccff, #003366); }
    .menu h1 { font-size: 64px; font-weight: bold; color: #00ffff; margin: 0; text-shadow: 2px 2px #000; }
    .splash { font-size: 24px; color: yellow; margin: 20px 0; font-style: italic; text-shadow: 1px 1px #000; animation: bounce 2s infinite alternate; }
    @keyframes bounce { 0% { transform: translateY(0); } 50% { transform: translateY(-10px); } 100% { transform: translateY(0); } }
    .button-row { display: flex; flex-direction: column; gap: 20px; margin-top: 20px; }
    .menu button, .death-screen button, .options-screen button {
      padding: 14px 28px;
      font-size: 18px;
      cursor: pointer;
      border: none;
      border-radius: 12px;
      background: linear-gradient(135deg, #00ffff, #007777);
      color: #002222;
      font-weight: bold;
      box-shadow: 0 6px 0 #004444, 0 10px 20px rgba(0,0,0,0.4);
      transition: transform 0.15s ease, box-shadow 0.15s ease, filter 0.15s ease;
    }
    .menu button:hover, .death-screen button:hover, .options-screen button:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 0 #004444, 0 14px 24px rgba(0,0,0,0.45);
      filter: brightness(1.1);
    }
    .menu button:active, .death-screen button:active, .options-screen button:active {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #004444, 0 6px 12px rgba(0,0,0,0.35);
      filter: brightness(0.95);
    }
    .credits-screen { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: #001a33; display: flex; flex-direction: column; align-items: center; justify-content: center; color: #00ffff; font-size: 32px; font-weight: bold; z-index: 20; display: none; }
    .death-screen { background: rgba(0,0,0,0.8); display: none; color: white; flex-direction: column; align-items: center; justify-content: center; z-index: 30; }
    .options-screen { background: #002233; display: none; flex-direction: column; align-items: center; justify-content: center; color: #00ffff; z-index: 25; }
    select, input { margin: 10px; padding: 5px; font-size: 16px; }
  </style>
</head>
<body>
<canvas id="game" width="800" height="300"></canvas>

<!-- Menu -->
<div class="menu" id="menu">
  <h1>Geometry Dash Mini</h1>
  <div class="splash" id="splash"></div>
  <div class="button-row">
    <button id="startBtn">Start Game</button>
    <button id="optionsBtn">Options</button>
    <button id="creditsBtn">Credits</button>
  </div>
</div>

<!-- Options -->
<div class="options-screen" id="optionsScreen">
  <h2>Player Settings</h2>
  <label>Shape: 
    <select id="playerShape">
      <option value="square">Square</option>
      <option value="circle">Circle</option>
      <option value="hexagon">Hexagon</option>
    </select>
  </label>
  <label>Color: <input type="color" id="playerColor" value="#ff88ff"></label>
  <h2>Game Mode</h2>
  <select id="gameMode">
    <option value="easy">Easy</option>
    <option value="normal" selected>Normal</option>
    <option value="hard">Hard</option>
  </select>
  <h2>Level</h2>
  <select id="levelSelect">
    <option value="1" selected>Level 1</option>
    <option value="2">Level 2</option>
    <option value="3">Level 3</option>
  </select>
  <button id="optionsBack">Back</button>
</div>

<!-- Credits -->
<div class="credits-screen" id="creditsScreen">
  Credits
  <div style="margin-top:20px;">David A</div>
  <button id="backBtn" style="margin-top:40px; padding:10px 20px; font-size:16px;">Back</button>
</div>

<!-- Death Screen -->
<div class="death-screen" id="deathScreen">
  <div id="finalScore" style="font-size:24px; margin-bottom:10px;"></div>
  <div id="highScoreDisplay" style="font-size:20px; margin-bottom:20px;"></div>
  <div class="button-row">
    <button id="homeBtn">Home</button>
    <button id="restartBtn">Restart</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

// UI elements
const menu = document.getElementById("menu");
const splashText = document.getElementById("splash");
const startBtn = document.getElementById("startBtn");
const optionsBtn = document.getElementById("optionsBtn");
const creditsBtn = document.getElementById("creditsBtn");
const optionsScreen = document.getElementById("optionsScreen");
const creditsScreen = document.getElementById("creditsScreen");
const backBtn = document.getElementById("backBtn");
const optionsBack = document.getElementById("optionsBack");
const deathScreen = document.getElementById("deathScreen");
const finalScore = document.getElementById("finalScore");
const highScoreDisplay = document.getElementById("highScoreDisplay");
const homeBtn = document.getElementById("homeBtn");
const restartBtn = document.getElementById("restartBtn");
const playerShapeSelect = document.getElementById("playerShape");
const playerColorInput = document.getElementById("playerColor");
const gameModeSelect = document.getElementById("gameMode");
const levelSelect = document.getElementById("levelSelect");

// Splash messages
const splashes = ["Made by David A", "Its just a game"];
function randomSplash() { splashText.textContent = splashes[Math.floor(Math.random() * splashes.length)]; }
randomSplash();
setInterval(randomSplash, 3000);

// Game variables
let player = { x: 80, y: 220, size: 30, yVel: 0, jumping: false, rotation: 0, color: '#888888', shape: 'square' };
let gravity = 0.8;
let jumpPower = -14;
let groundY = 250;
let baseSpeed = 6;
let speed = baseSpeed;
let obstacles = [], flyingObstacles = [], frame = 0, score = 0, gameOver = false;
const stars = Array.from({ length: 50 }, () => ({ x: Math.random()*canvas.width, y: Math.random()*(groundY-50), radius: Math.random()*2+1 }));
let loopId;

// Particles
let particles = [];

// Highscore
let highScore = localStorage.getItem('geoDashHighScore') ? parseInt(localStorage.getItem('geoDashHighScore')) : 0;

// Spawn obstacles
function spawnObstacle() {
  let yPos = groundY-30;
  obstacles.push({ x: canvas.width, y: yPos, w: 35, h: 35 });
  if (Math.random() < 0.4) obstacles.push({ x: canvas.width+40, y: yPos, w: 35, h: 35 });
  if (Math.random() < 0.3) flyingObstacles.push({ x: canvas.width + 70, y: yPos - 60, w: 25, h: 25, speedMultiplier: 1.1 });
}

// Reset game
function resetGame() {
  obstacles = [];
  flyingObstacles = [];
  frame = 0;
  score = 0;
  speed = baseSpeed;
  gameOver = false;
  player.y = 220;
  player.yVel = 0;
  player.jumping = false;
  player.rotation = 0;
  deathScreen.style.display = 'none';
}

// Show death screen
function showDeathScreen() {
  gameOver = true;

  // Death particles
  for(let i=0;i<30;i++){
    particles.push({
      x: player.x + player.size/2,
      y: player.y + player.size/2,
      vx: (Math.random()-0.5)*5,
      vy: (Math.random()-0.5)*5,
      size: Math.random()*4+2,
      life: 40
    });
  }

  finalScore.textContent = 'Score: ' + score;
  if(score > highScore) {
    highScore = score;
    localStorage.setItem('geoDashHighScore', highScore);
  }
  highScoreDisplay.textContent = 'High Score: ' + highScore;
  deathScreen.style.display = 'flex';
  if(loopId) cancelAnimationFrame(loopId);
}

// Update and draw
function update() {
  ctx.clearRect(0,0,canvas.width,canvas.height);

  // Sky
  const skyGrad = ctx.createLinearGradient(0,0,0,groundY);
  skyGrad.addColorStop(0,'#001a33');
  skyGrad.addColorStop(1,'#003366');
  ctx.fillStyle = skyGrad;
  ctx.fillRect(0,0,canvas.width,groundY);

  // Stars
  stars.forEach(s => { ctx.fillStyle='white'; ctx.beginPath(); ctx.arc(s.x,s.y,s.radius,0,Math.PI*2); ctx.fill(); });

  if (!gameOver) {
    frame++; score++;
    speed = baseSpeed;
    if(gameModeSelect.value==='hard') speed += 3;
    if(gameModeSelect.value==='easy') speed -= 2;

    // Player physics
    player.yVel += gravity;
    player.y += player.yVel;
    if(player.y >= 220) { player.y = 220; player.yVel = 0; player.jumping = false; player.rotation = 0; }

    if(frame % 80 === 0) spawnObstacle();
    obstacles.forEach(o => o.x -= speed);
    flyingObstacles.forEach(o => o.x -= speed * o.speedMultiplier);

    obstacles = obstacles.filter(o => o.x + o.w > 0);
    flyingObstacles = flyingObstacles.filter(o => o.x + o.w > 0);

    // Collision
    obstacles.concat(flyingObstacles).forEach(o => {
      if(player.x < o.x + o.w && player.x + player.size > o.x &&
         player.y < o.y + o.h && player.y + player.size > o.y) showDeathScreen();
    });

    if(player.jumping) player.rotation += 0.1;
  }

  // Ground
  const groundGrad = ctx.createLinearGradient(0,groundY,0,groundY+12);
  groundGrad.addColorStop(0,'#00ffff');
  groundGrad.addColorStop(1,'#004444');
  ctx.fillStyle = groundGrad;
  ctx.fillRect(0,groundY,canvas.width,6);

  // Particles
  particles.forEach((p, i) => {
    p.x += p.vx;
    p.y += p.vy;
    p.life -= 1;
    p.size *= 0.96;
    if(p.life <= 0 || p.size <= 0) particles.splice(i,1);
    else {
      ctx.fillStyle = `rgba(200,200,200,${p.life/30})`;
      ctx.beginPath();
      ctx.arc(p.x,p.y,p.size,0,Math.PI*2);
      ctx.fill();
    }
  });

  // Player
  ctx.save();
  ctx.translate(player.x + player.size/2, player.y + player.size/2);
  ctx.rotate(player.rotation);
  ctx.fillStyle = player.color;
  if(player.shape === 'square') ctx.fillRect(-player.size/2,-player.size/2,player.size,player.size);
  if(player.shape === 'circle') { ctx.beginPath(); ctx.arc(0,0,player.size/2,0,Math.PI*2); ctx.fill(); }
  if(player.shape === 'hexagon') { ctx.beginPath(); for(let i=0;i<6;i++){ ctx.lineTo(player.size/2*Math.cos(Math.PI/3*i), player.size/2*Math.sin(Math.PI/3*i)); } ctx.closePath(); ctx.fill(); }
  ctx.strokeStyle='#fff'; ctx.lineWidth=2; ctx.strokeRect(-player.size/2,-player.size/2,player.size,player.size);
  const eyeW = player.size/6; const eyeH = player.size/4; ctx.fillStyle='#000';
  ctx.fillRect(-eyeW-3, -eyeH/2, 6, 8); ctx.fillRect(eyeW-3, -eyeH/2, 6, 8);
  ctx.restore();

  // Obstacles
  obstacles.forEach(o => {
    ctx.fillStyle='#00ffff';
    ctx.beginPath();
    ctx.moveTo(o.x,o.y+o.h);
    ctx.lineTo(o.x+o.w/2,o.y);
    ctx.lineTo(o.x+o.w,o.y+o.h);
    ctx.closePath(); ctx.fill();
  });

  flyingObstacles.forEach(o => {
    const cx = o.x + o.w/2, cy = o.y + o.h/2, r = o.w/2;
    const bodyGrad = ctx.createRadialGradient(cx-2,cy-2,r/4,cx,cy,r);
    bodyGrad.addColorStop(0,'#888'); bodyGrad.addColorStop(1,'#222'); ctx.fillStyle = bodyGrad;
    ctx.beginPath(); ctx.arc(cx,cy,r,0,Math.PI*2); ctx.fill();
    ctx.strokeStyle='#fff'; ctx.lineWidth=1.5; ctx.stroke();
    ctx.fillStyle='#00ffff';
    ctx.beginPath(); ctx.arc(cx - r/3, cy - r/5, r/6, 0, Math.PI*2); ctx.arc(cx + r/3, cy - r/5, r/6, 0, Math.PI*2); ctx.fill();
    ctx.strokeStyle='#000'; ctx.lineWidth=1.5; ctx.beginPath(); ctx.moveTo(cx - r/3, cy + r/4); ctx.lineTo(cx + r/3, cy + r/4); ctx.stroke();
  });

  // Score
  ctx.fillStyle='white'; ctx.font='16px Arial';
  ctx.fillText('Score: ' + score, 10, 20);
  ctx.fillText('High Score: ' + highScore, 10, 40);
}

function loop(){ loopId = requestAnimationFrame(loop); update(); }
function jump(){ 
  if(!player.jumping && !gameOver){ 
    player.yVel = jumpPower; 
    player.jumping = true; 

    // Jump particles
    for(let i=0;i<5;i++){
      particles.push({
        x: player.x + player.size/2,
        y: player.y + player.size,
        vx: (Math.random()-0.5)*2,
        vy: Math.random()*-2,
        size: Math.random()*3+1,
        life: 30
      });
    }

  } else if(gameOver) showDeathScreen(); 
}
window.addEventListener('keydown', e=>{ if(e.code==='Space') jump(); });
canvas.addEventListener('click', jump);

startBtn.addEventListener('click',()=>{ menu.style.display='none'; resetGame(); loop(); });
restartBtn.addEventListener('click',()=>{ deathScreen.style.display='none'; resetGame(); loop(); });
optionsBtn.addEventListener('click',()=>{ menu.style.display='none'; optionsScreen.style.display='flex'; });
optionsBack.addEventListener('click',()=>{ optionsScreen.style.display='none'; menu.style.display='flex'; });
creditsBtn.addEventListener('click',()=>{ menu.style.display='none'; creditsScreen.style.display='flex'; });
backBtn.addEventListener('click',()=>{ creditsScreen.style.display='none'; menu.style.display='flex'; });
homeBtn.addEventListener('click',()=>{ deathScreen.style.display='none'; resetGame(); menu.style.display='flex'; });
playerShapeSelect.addEventListener('change',()=>{ player.shape=playerShapeSelect.value; });
playerColorInput.addEventListener('change',()=>{ player.color=playerColorInput.value; });
</script>
</body>
</html>
