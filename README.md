quiz-site/
│
├─ index.html       ← page principale du quiz
├─ style.css        ← styles et animations
├─ app.js           ← logique quiz et animations
├─ questions.json   ← toutes les questions (par thème et niveau)
├─ assets/          ← images, sons, badges
└─ README.md
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>MindQuest - Quiz Gamifié</title>
<link rel="stylesheet" href="style.css">
<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>
</head>
<body>

<h1>MindQuest</h1>
<div id="theme-selection">
  <h3>Choisis un thème :</h3>
  <button onclick="startQuiz('Langues')">Langues</button>
  <button onclick="startQuiz('Maths')">Maths</button>
  <button onclick="startQuiz('Histoire')">Histoire</button>
</div>

<div id="quiz-container" class="hidden"></div>
<div id="score"></div>
<div id="level"></div>
<div id="badge"></div>
<div id="timer"></div>
<div id="leaderboard"></div>

<script src="app.js"></script>
</body>
</html>
body { font-family: Arial, sans-serif; text-align:center; background:#f0f4f7; padding:20px;}
h1 { color:#333;}
button, .option { cursor:pointer; border-radius:8px; padding:10px; margin:5px; border:none; font-size:1em;}
.option { background:#fff; border:1px solid #333; width:220px; transition:0.2s;}
.option:hover { background:#d1e7dd;}
#quiz-container { margin-top:20px;}
#score, #level, #badge, #timer { margin-top:15px; font-size:1.1em;}
#leaderboard { margin-top:20px;}
.hidden { display:none; }
let currentQuestion=0, score=0, level=1, selectedTheme="", timerInterval, timeLeft=20;
let questions=[];

// ✅ Charger les questions depuis JSON
fetch('questions.json')
.then(response => response.json())
.then(data => window.allQuestions = data);

function startQuiz(theme){
  selectedTheme = theme;
  currentQuestion = 0;
  score = 0;
  level = 1;
  questions = window.allQuestions[selectedTheme];
  document.getElementById('theme-selection').classList.add('hidden');
  document.getElementById('quiz-container').classList.remove('hidden');
  showQuestion();
}

function showQuestion(){
  if(currentQuestion >= questions.length){ finishQuiz(); return; }
  const q = questions[currentQuestion];
  let html = `<div class="question">${q.q}</div>`;
  q.options.forEach((opt,i)=> html+=`<div class="option" onclick="checkAnswer(${i})">${opt}</div>`);
  document.getElementById('quiz-container').innerHTML = html;

  // Timer
  clearInterval(timerInterval);
  timeLeft = 20;
  document.getElementById('timer').innerText = `Temps restant : ${timeLeft}s`;
  timerInterval = setInterval(()=>{
    timeLeft--;
    document.getElementById('timer').innerText = `Temps restant : ${timeLeft}s`;
    if(timeLeft<=0){ clearInterval(timerInterval); alert("Temps écoulé ! 😢"); currentQuestion++; showQuestion(); updateLevel(); }
  },1000);

  updateStatus();
}

function checkAnswer(selected){
  clearInterval(timerInterval);
  const q = questions[currentQuestion];
  if(selected===q.answer){ score += q.points; alert(`Correct ! 🎉 +${q.points} pts\n${q.explanation}`); }
  else { alert(`Incorrect 😢\n${q.explanation}`); }
  currentQuestion++; updateLevel(); showQuestion();
}

function updateStatus(){
  document.getElementById('score').innerText = `Score : ${score} pts`;
  document.getElementById('level').innerText = `Niveau : ${level}`;
  document.getElementById('badge').innerText = getBadge(score);
}

function getBadge(points){
  if(points>=40) return "🏆 Grand Maître !";
  if(points>=30) return "🎖️ Expert !";
  if(points>=15) return "🥇 Débutant !";
  return "";
}

function updateLevel(){ level = Math.floor(score/20)+1; }

function finishQuiz(){
  clearInterval(timerInterval);
  document.getElementById('quiz-container').innerHTML = `<h2>Quiz terminé !</h2><p>Score : ${score} pts</p>`;
  saveScore(score, selectedTheme);
  showLeaderboard();
}

function saveScore(points, theme){
  let leaderboard = JSON.parse(localStorage.getItem(`leaderboard_${theme}`) || "[]");
  leaderboard.push(points);
  leaderboard.sort((a,b)=>b-a);
  if(leaderboard.length>5) leaderboard.pop();
  localStorage.setItem(`leaderboard_${theme}`,JSON.stringify(leaderboard));
}

function showLeaderboard(){
  let leaderboard = JSON.parse(localStorage.getItem(`leaderboard_${selectedTheme}`) || "[]");
  let html = `<h3>Top 5 Scores (${selectedTheme}) :</h3><ol>`;
  leaderboard.forEach(s=>html+=`<li>${s} pts</li>`);
  html+="</ol>";
  document.getElementById('leaderboard').innerHTML = html;
}
{
  "Langues":[
    {"q":"Hello en espagnol ?","options":["Hola","Bonjour","Ciao","Hallo"],"answer":0,"points":10,"level":1,"explanation":"Hola = Hello"},
    {"q":"Merci en anglais ?","options":["Thank you","Gracias","Merci","Danke"],"answer":0,"points":10,"level":1,"explanation":"Thank you = Merci"}
  ],
  "Maths":[
    {"q":"5+7 = ?","options":["10","11","12","13"],"answer":2,"points":10,"level":1,"explanation":"5+7=12"},
    {"q":"9x3 = ?","options":["27","26","28","29"],"answer":0,"points":15,"level":2,"explanation":"9x3=27"}
  ],
  "Histoire":[
    {"q":"Qui a peint la Joconde ?","options":["Michel-Ange","Raphaël","Léonard de Vinci","Van Gogh"],"answer":2,"points":10,"level":1,"explanation":"Léonard de Vinci"}
  ]
}
