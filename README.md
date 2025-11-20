<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mindful Ladders</title>
<style>
body { font-family: Arial, sans-serif; background-color: #f9f9f9; text-align: center; padding: 20px;}
h1 { margin-bottom: 10px;}
#board { display: grid; grid-template-columns: repeat(10, 50px); grid-gap: 2px; justify-content: center; margin: 20px auto; }
.tile { width: 50px; height: 50px; background: #fff; border: 1px solid #ccc; display: flex; align-items: center; justify-content: center; font-size: 12px; position: relative; }
.player { width: 15px; height: 15px; border-radius: 50%; position: absolute; bottom: 2px; left: 2px; border: 1px solid #000; }
button { padding: 10px 20px; margin: 5px; cursor: pointer; }
#questionArea { margin-top: 20px; }
.hidden { display: none; }
</style>
</head>
<body>

<h1>🌿 Mindful Ladders 🌿</h1>

<div id="setup">
  <h2>Setup Players</h2>
  <label>Number of Players (1-4): <input type="number" id="numPlayers" min="1" max="4" value="1"></label>
  <button onclick="startGame()">Start Game</button>

  <div id="musicSelection">
    <h3>🎵 Choose Background Music</h3>
    <select id="musicGenre">
      <option value="">--Select Genre--</option>
      <option value="pop">Pop</option>
      <option value="kpop">K-pop</option>
      <option value="lofi">Lofi</option>
      <option value="instrumental">Instrumental</option>
    </select>
    <button onclick="playMusic()">Play Music</button>
    <button onclick="pauseMusic()">Pause Music</button>
  </div>
</div>

<div id="game" class="hidden">
  <div id="board"></div>
  <div id="controls">
    <h2 id="turnTitle"></h2>
    <button id="rollBtn" onclick="rollDice()">Roll Dice 🎲</button>
    <div id="playerStatus"></div>
  </div>
  <div id="questionArea" class="hidden">
    <p id="questionText"></p>
    <input type="text" id="answerInput" placeholder="Type your answer here">
    <button onclick="submitAnswer()">Answer</button>
    <button id="skipBtn" onclick="skipQuestion()">Skip</button>
    <button id="swapBtn" onclick="swapQuestion()">Swap Question</button>
  </div>
</div>

<div id="endGame" class="hidden">
  <h2>🏁 Game Over!</h2>
  <div id="finalStatus"></div>
</div>

<audio id="bgMusic" loop></audio>

<script>
// --- Question Decks ---
const mindfulQuestions = [
  "How are you feeling today?",
  "What is one thing you are grateful for?",
  "What is something you learned from a mistake?",
  "How can you stay calm when things do not go your way?",
  "What is one thing that makes you feel peaceful or relaxed?"
];
const ladderQuestions = {
  "What healthy habit reduces your stress?": ["exercise", "meditation", "deep breathing", "walk", "music"],
  "Share something that cheers you up after a long day.": ["music", "friends", "game", "exercise"],
  "Who do you turn to when you need encouragement?": ["parents", "friends", "teacher", "mentor"],
  "Name a simple activity that helps you feel calm.": ["music", "reading", "stretching", "walking"],
  "What motivates you to keep trying when things are hard?": ["goals", "family", "self-belief", "music"]
};
const snakeQuestions = {
  "What usually causes you stress?": ["exams", "homework", "pressure", "deadlines", "arguments"],
  "How can you take a short break when stressed?": ["walk", "stretch", "meditation", "breathing", "listen to music"],
  "What is one thing you learned from a mistake?": ["learned patience", "try again", "plan better", "ask for help"],
  "What should you do if you feel overwhelmed?": ["take a break", "breathe", "talk to someone", "meditate"],
  "Name a common distraction that increases your stress.": ["phone", "noise", "multitasking", "social media"]
};

// --- Music Library ---
const musicLibrary = {
  pop: ["music/pop_sunny.mp3","music/pop_cute.mp3","music/pop_ukulele.mp3"],
  kpop: ["music/kpop_energy.mp3","music/kpop_happy_rock.mp3","music/kpop_cute.mp3"],
  lofi: ["music/lofi_slow_motion.mp3","music/lofi_better_days.mp3","music/lofi_dreams.mp3"],
  instrumental: ["music/instrumental_going_higher.mp3","music/instrumental_evolution.mp3","music/instrumental_energy.mp3"]
};

// --- Music Functions ---
const bgMusic = document.getElementById("bgMusic");
function playMusic(){
  const genre = document.getElementById("musicGenre").value;
  if(!genre){ alert("Select a genre!"); return; }
  const tracks = musicLibrary[genre];
  bgMusic.src = tracks[Math.floor(Math.random()*tracks.length)];
  bgMusic.play();
}
function pauseMusic(){ bgMusic.pause(); }

// --- Players & Board ---
let players=[],currentPlayer=0,snakes=[],ladders=[],awaitingAnswer=false,currentQuestionType="",currentQuestion="",roundNum=1,swapCount={};
class Player{constructor(name,color){this.name=name;this.position=1;this.color=color;this.token=null;}}

// --- Game Setup ---
function startGame(){
  const num=parseInt(document.getElementById("numPlayers").value);
  const colors=["red","blue","green","orange"];
  let names=[];
  for(let i=0;i<num;i++){
    let pname=prompt(`Enter name for Player ${i+1}:`)||`Player${i+1}`;
    names.push(pname);
  }
  players=names.map((n,i)=>new Player(n,colors[i]));
  players.forEach(p=>swapCount[p.name]={mindful:3,ladders:3,snakes:3});

  document.getElementById("setup").classList.add("hidden");

  generateSnakesAndLadders(roundNum);
  drawBoard();
  mindfulQuestion();
}

// --- Generate Snakes & Ladders ---
function generateSnakesAndLadders(round){
  const baseSnakes = 3, baseLadders = 5;
  const snakesCount = baseSnakes + (round-1);
  const laddersCount = baseLadders + 2*(round-1);
  let availableTiles = Array.from({length: 99}, (_, i) => i + 2);

  snakes = [];
  for(let i=0;i<snakesCount;i++){
    let idx=Math.floor(Math.random()*availableTiles.length);
    snakes.push(availableTiles[idx]);
    availableTiles.splice(idx,1);
  }

  availableTiles = availableTiles.filter(t=>t<=90);
  ladders = [];
  for(let i=0;i<laddersCount;i++){
    let idx=Math.floor(Math.random()*availableTiles.length);
    ladders.push(availableTiles[idx]);
    availableTiles.splice(idx,1);
  }
}

// --- Draw Board ---
function drawBoard(){
  const board=document.getElementById("board");
  board.innerHTML="";
  for(let i=100;i>=1;i--){
    const tile=document.createElement("div");
    tile.classList.add("tile");
    tile.id=`tile${i}`;
    tile.innerText=i;
    if(snakes.includes(i)) tile.style.backgroundColor="#fdd"; // red snake
    if(ladders.includes(i)) tile.style.backgroundColor="#dfd"; // green ladder
    board.appendChild(tile);
  }
  players.forEach(p=>{
    const token=document.createElement("div");
    token.classList.add("player");
    token.style.background=p.color;
    p.token=token;
    document.getElementById("tile1").appendChild(token);
  });
}

// --- Mindful Question ---
function mindfulQuestion(){
  const player = players[currentPlayer];
  currentQuestionType="mindful";
  currentQuestion=mindfulQuestions[Math.floor(Math.random()*mindfulQuestions.length)];
  document.getElementById("questionArea").classList.remove("hidden");
  document.getElementById("questionText").innerText=`${player.name}, Mindful Check-in: ${currentQuestion}`;
  document.getElementById("rollBtn").disabled=true;
}

// --- Submit Answer ---
function submitAnswer(){
  const player=players[currentPlayer];
  document.getElementById("questionArea").classList.add("hidden");
  document.getElementById("answerInput").value="";
  document.getElementById("rollBtn").disabled=false;
  if(currentQuestionType==="mindful"){
    rollDice();
  } else if(currentQuestionType==="ladder"){
    moveUp(player,5);
  } else if(currentQuestionType==="snake"){
    alert(`${player.name} avoids the snake!`);
  }
}

// --- Skip ---
function skipQuestion(){
  const player=players[currentPlayer];
  if(currentQuestionType==="mindful"){
    alert(`${player.name} skipped the Mindful question. Turn ends.`);
    nextTurn();
  } else if(currentQuestionType==="ladder"){
    alert(`${player.name} skipped. Stay on ladder tile.`);
    nextTurn();
  } else if(currentQuestionType==="snake"){
    alert(`${player.name} skipped. Slide down 5 tiles!`);
    moveDown(player,5);
  }
  document.getElementById("questionArea").classList.add("hidden");
  document.getElementById("answerInput").value="";
  document.getElementById("rollBtn").disabled=false;
}

// --- Swap Question ---
function swapQuestion(){
  const player=players[currentPlayer];
  let typeKey=currentQuestionType==="mindful"?"mindful":(currentQuestionType==="ladder"?"ladders":"snakes");
  if(swapCount[player.name][typeKey]>0){
    swapCount[player.name][typeKey]--;
    if(currentQuestionType==="mindful") currentQuestion=mindfulQuestions[Math.floor(Math.random()*mindfulQuestions.length)];
    else if(currentQuestionType==="ladder") currentQuestion=Object.keys(ladderQuestions)[Math.floor(Math.random()*Object.keys(ladderQuestions).length)];
    else currentQuestion=Object.keys(snakeQuestions)[Math.floor(Math.random()*Object.keys(snakeQuestions).length)];
    document.getElementById("questionText").innerText=currentQuestion;
    alert(`Question swapped! Remaining swaps: ${swapCount[player.name][typeKey]}`);
  } else {
    alert("No swaps remaining for this card type this round.");
  }
}

// --- Dice Roll ---
function rollDice(){
  const roll=Math.floor(Math.random()*6)+1;
  const player=players[currentPlayer];
  alert(`${player.name} rolled a ${roll}!`);
  moveToken(player,roll);
}

// --- Move Player ---
function moveToken(player,steps){
  let target = Math.min(player.position + steps,100);
  player.position=target;
  document.getElementById(`tile${player.position}`).appendChild(player.token);
  checkTile(player);
}

// --- Check Tile ---
function checkTile(player){
  if(ladders.includes(player.position)){
    currentQuestionType="ladder";
    currentQuestion=Object.keys(ladderQuestions)[Math.floor(Math.random()*Object.keys(ladderQuestions).length)];
    document.getElementById("questionArea").classList.remove("hidden");
    document.getElementById("questionText").innerText=`${player.name} landed on a Ladder! ${currentQuestion}`;
    document.getElementById("rollBtn").disabled=true;
  } else if(snakes.includes(player.position)){
    currentQuestionType="snake";
    currentQuestion=Object.keys(snakeQuestions)[Math.floor(Math.random()*Object.keys(snakeQuestions).length)];
    document.getElementById("questionArea").classList.remove("hidden");
    document.getElementById("questionText").innerText=`${player.name} landed on a Snake! ${currentQuestion}`;
    document.getElementById("rollBtn").disabled=true;
  } else {
    checkWinner(player);
    nextTurn();
  }
}

// --- Move Up / Down ---
function moveUp(player,steps){ player.position=Math.min(100,player.position+steps); document.getElementById(`tile${player.position}`).appendChild(player.token); nextTurn();}
function moveDown(player,steps){ player.position=Math.max(1,player.position-steps); document.getElementById(`tile${player.position}`).appendChild(player.token); nextTurn();}

// --- Turn Management ---
function nextTurn(){ currentPlayer=(currentPlayer+1)%players.length; mindfulQuestion(); }

// --- Check Winner ---
function checkWinner(player){
  if(player.position>=100){
    alert(`${player.name} wins!`);
    document.getElementById("endGame").classList.remove("hidden");
    document.getElementById("game").classList.add("hidden");
    document.getElementById("finalStatus").innerHTML=players.map(p=>`${p.name}: Tile ${p.position}`).join("<br>");
    setTimeout(()=>{if(confirm("Play again?")){ roundNum++; resetGame(); }else{ alert("Hope you enjoyed the game!"); }},500);
  }
}

// --- Reset Game ---
function resetGame(){
  players.forEach(p=>{p.position=1; swapCount[p.name]={mindful:3,ladders:3,snakes:3}; document.getElementById(`tile1`).appendChild(p.token);});
  generateSnakesAndLadders(roundNum);
  drawBoard();
  document.getElementById("endGame").classList.add("hidden");
  document.getElementById("game").classList.remove("hidden");
  currentPlayer=0;
  mindfulQuestion();
}
</script>

</body>
</html>
