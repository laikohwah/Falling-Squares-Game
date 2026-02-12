<!DOCTYPE html>
<html>
<head>
<title>Falling Squares Game</title>
<style>
body {
    margin: 0;
    background: #111;
    overflow: hidden;
    font-family: Arial, sans-serif;
    color: white;
}
#hud {
    position: fixed;
    top: 10px;
    left: 10px;
    font-size: 24px;
    display: flex;
    align-items: center;
    gap: 30px;
}
button {
    font-size: 16px;
    cursor: pointer;
}
.square, .powerup, .penalty {
    position: absolute;
    width: 40px;
    height: 40px;
    cursor: pointer;
}
.square { background: #00ff00; } /* green squares */
.powerup { background: yellow; border-radius:50%; }
.penalty { background: red; border-radius:5px; }
#gameOver {
    display: none;
    position: fixed;
    top: 40%;
    width: 100%;
    text-align: center;
    font-size: 32px;
}
#newHigh {
    color: gold;
    font-size: 28px;
    margin-top: 10px;
}
#modeScreen {
    position: fixed;
    top:0; left:0; width:100%; height:100%;
    background:#222;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    gap:20px;
    font-size:28px;
    color:white;
}
#modeDescription {
    text-align:center;
    margin-bottom:10px;
    font-size:20px;
    color:#ccc;
    min-height:60px;
}
#leaderboard {
    margin-top:25px;
    text-align:center;
}
#leaderboardList {
    padding-left:20px;
    text-align:left;
    display:inline-block;
    margin-top:10px;
}
#leaderboardList li.first { color: gold; font-weight: bold; }
#leaderboardList li.second { color: silver; font-weight: bold; }
#leaderboardList li.third { color: #cd7f32; font-weight: bold; } /* bronze */
</style>
</head>
<body>

<div id="modeScreen">
    <div>Select Game Mode</div>
    <div id="modeDescription">Hover over a mode to see description</div>
    <button onmouseover="showModeDesc('time')" onclick="startGame('time')">Time Attack ⏳</button>
    <button onmouseover="showModeDesc('endless')" onclick="startGame('endless')">Endless 🔄</button>
    <button onmouseover="showModeDesc('challenge')" onclick="startGame('challenge')">Challenge ⚡</button>

    <div id="leaderboard">
        <div style="font-size:22px;">🏆 Leaderboard</div>
        <ol id="leaderboardList"></ol>
    </div>
</div>

<div id="hud" style="display:none">
    <div id="scoreContainer">Score: <span id="score">0</span></div>
    <div id="livesContainer">❤️❤️❤️</div>
    <div id="timerContainer" style="display:none">⏱ <span id="timer">60</span></div>
    <button onclick="togglePause()">Pause</button>
</div>

<div id="gameOver">
    GAME OVER<br>
    <span id="newHigh"></span><br>
    Press R to Restart
</div>

<script>
// -------- LEADERBOARD SYSTEM --------
function getScores(){
    let scores = JSON.parse(localStorage.getItem("fallingSquaresScores") || "[]");
    scores.sort((a,b)=>b.score - a.score); // always sort descending
    return scores;
}

function saveScore(name, score){
    let scores = getScores();
    scores.push({name, score});
    scores.sort((a,b)=>b.score - a.score);
    scores = scores.slice(0,5);
    localStorage.setItem("fallingSquaresScores", JSON.stringify(scores));
    return scores[0].score;
}

function renderLeaderboard(){
    const list = document.getElementById("leaderboardList");
    if(!list) return;
    list.innerHTML = "";
    const scores = getScores();
    if(scores.length === 0){
        list.innerHTML = "<li>No scores yet</li>";
        return;
    }
    scores.forEach((entry,index)=>{
        const li = document.createElement("li");
        let medal = "";
        if(index === 0) { medal = "⭐ 1st place: "; li.classList.add("first"); }
        else if(index === 1) { medal = "🥈 2nd place: "; li.classList.add("second"); }
        else if(index === 2) { medal = "🥉 3rd place: "; li.classList.add("third"); }
        li.textContent = medal + entry.name + " — " + entry.score;
        list.appendChild(li);
    });
}

// --- Game variables ---
let score = 0, lives = 3, speed = 2, paused = false;
let gameRunning = false, squares = [], mode = '', timer = 60;
let spawnInterval = null, updateInterval = null, timerInterval = null;

// --- Mode descriptions ---
const modeDescriptions = {
    time: "Time Attack ⏳: Get the highest score in 60 seconds.",
    endless: "Endless 🔄: Survive as long as possible.",
    challenge: "Challenge ⚡: Penalty squares appear. Much harder!"
};
function showModeDesc(modeKey){
    document.getElementById('modeDescription').innerText = modeDescriptions[modeKey] || "";
}

// --- Start game ---
function startGame(selectedMode){
    mode = selectedMode;
    document.getElementById('modeScreen').style.display = 'none';
    document.getElementById('hud').style.display = 'flex';
    document.getElementById('newHigh').innerText = "";
    speed = (mode==='challenge') ? 4 : 2;
    document.getElementById('timerContainer').style.display = (mode==='time') ? 'block' : 'none';
    restartGame(true);
}

// --- HUD ---
function updateHearts(){
    document.getElementById("livesContainer").innerHTML = "❤️".repeat(lives);
}

// --- Pause ---
function togglePause(){
    if(!gameRunning) return;
    paused = !paused;
    document.querySelector("#hud button").innerText = paused ? "Resume" : "Pause";
}

// --- Restart / menu ---
function restartGame(skipModeScreen=false){
    clearInterval(spawnInterval); clearInterval(updateInterval); clearInterval(timerInterval);
    spawnInterval = updateInterval = timerInterval = null;
    squares.forEach(sq=>sq.remove());
    squares = [];
    score=0; lives=3; speed=(mode==='challenge')?4:2; paused=false;
    updateHearts();
    document.getElementById("score").innerText = score;
    document.getElementById("gameOver").style.display = "none";
    document.getElementById('newHigh').innerText = "";
    if(skipModeScreen){
        gameRunning = true;
        startIntervals();
    } else {
        gameRunning = false;
        document.getElementById('modeScreen').style.display='flex';
        document.getElementById('hud').style.display='none';
        document.getElementById('timerContainer').style.display='none';
        renderLeaderboard();
    }
}

// --- Start intervals ---
function startIntervals(){
    if(mode==='time'){
        timer = 60;
        document.getElementById('timer').innerText = timer;
        timerInterval = setInterval(()=>{
            if(!paused && gameRunning){
                timer--;
                document.getElementById('timer').innerText = timer;
                if(timer<=0) gameOver();
            }
        },1000);
    }
    spawnInterval = setInterval(()=>{
        if(!paused && gameRunning){
            createSquare();
            if(Math.random()<0.2) createPowerUp();
        }
    },800);
    updateInterval = setInterval(update,16);
}

// --- Create square ---
function createSquare(){
    if(!gameRunning || paused) return;
    const sq = document.createElement('div');
    sq.className = (mode==='challenge' && Math.random()<0.2)?'penalty':'square';
    sq.style.left = Math.random()*(window.innerWidth-40)+'px';
    sq.style.top = '0px';
    sq.y = 0;
    function collect(){
        if(paused) return;
        if(sq.className==='square'){
            score++;
            speed+=0.2;
            document.getElementById('score').innerText = score;
        } else {
            lives--;
            updateHearts();
            if(lives<=0) gameOver();
        }
        sq.remove();
        squares = squares.filter(s=>s!==sq);
    }
    sq.addEventListener('click', collect);
    sq.addEventListener('touchstart', collect);
    document.body.appendChild(sq);
    squares.push(sq);
}

// --- Power-up ---
function createPowerUp(){
    if(!gameRunning || paused) return;
    const pu = document.createElement('div');
    pu.className='powerup';
    pu.style.left = Math.random()*(window.innerWidth-40)+'px';
    pu.style.top='0px';
    pu.y = 0;
    function collect(){
        if(paused) return;
        pu.remove();
        squares = squares.filter(s=>s!==pu);
        activatePowerUp();
    }
    pu.addEventListener('click', collect);
    pu.addEventListener('touchstart', collect);
    document.body.appendChild(pu);
    squares.push(pu);
}

function activatePowerUp(){
    let originalSpeed = speed;
    speed /= 2;
    setTimeout(()=>{speed = originalSpeed;},5000);
}

// --- Update loop ---
function update(){
    if(paused || !gameRunning) return;
    squares.forEach(sq=>{
        sq.y += speed;
        sq.style.top = sq.y+'px';
        if(sq.y > window.innerHeight){
            sq.remove();
            squares = squares.filter(s=>s!==sq);
            if(sq.className==='square'){
                lives--;
                updateHearts();
                if(lives<=0) gameOver();
            }
        }
    });
}

// --- Game over ---
function gameOver(){
    gameRunning = false;
    const previousTop = getScores()[0]?.score || 0;
    let playerName = prompt("Enter your name for leaderboard:");
    if(playerName && playerName.trim() !== ""){
        const topScore = saveScore(playerName.trim(), score);
        if(score > previousTop){
            document.getElementById('newHigh').innerText = "🎉 NEW HIGH SCORE! 🎉";
        }
    }
    document.getElementById('gameOver').style.display='block';
    renderLeaderboard();
    clearInterval(spawnInterval);
    clearInterval(updateInterval);
    clearInterval(timerInterval);
}

// --- Keyboard ---
document.addEventListener('keydown', (e)=>{
    if(e.key==='p' || e.key==='P') togglePause();
    if(e.key==='r' || e.key==='R') restartGame();
});

// Show leaderboard on first page load
renderLeaderboard();
</script>
</body>
</html>
