<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz das Abelhas - Guardiãs da Vida</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family: Arial, sans-serif;
}

body{
    background: linear-gradient(to bottom,#87CEEB,#E6F7FF);
    text-align:center;
}

header{
    background:#FFD700;
    padding:20px;
    box-shadow:0 2px 5px rgba(0,0,0,0.2);
}

header h1{
    color:#5C3B00;
}

.hero{
    padding:40px;
}

.hero img{
    width:180px;
}

.hero p{
    margin-top:20px;
    font-size:20px;
    color:#333;
}

#quiz-container{
    max-width:700px;
    margin:30px auto;
    background:white;
    padding:30px;
    border-radius:20px;
    box-shadow:0 0 15px rgba(0,0,0,0.2);
}

#question{
    font-size:24px;
    margin-bottom:20px;
}

.option{
    display:block;
    width:100%;
    margin:10px 0;
    padding:15px;
    border:none;
    border-radius:10px;
    background:#F4C542;
    cursor:pointer;
    font-size:18px;
    transition:0.3s;
}

.option:hover{
    background:#FFB700;
}

#feedback{
    margin-top:20px;
    font-size:20px;
    font-weight:bold;
}

#score{
    margin-top:15px;
    font-size:18px;
}

#nextBtn{
    margin-top:20px;
    padding:12px 25px;
    border:none;
    border-radius:10px;
    background:#28a745;
    color:white;
    cursor:pointer;
    display:none;
    font-size:18px;
}

footer{
    margin-top:40px;
    background:#FFD700;
    padding:15px;
}

.progress{
    width:100%;
    height:20px;
    background:#ddd;
    border-radius:10px;
    margin-bottom:20px;
}

.progress-bar{
    height:20px;
    width:0%;
    background:#28a745;
    border-radius:10px;
    transition:0.5s;
}
</style>
</head>

<body>

<header>
    <h1>🐝 Quiz das Abelhas: Guardiãs da Vida 🐝</h1>
</header>

<section class="hero">
    <img src="https://cdn-icons-png.flaticon.com/512/616/616494.png" alt="Abelha">
    <p>
        Descubra como as abelhas ajudam a natureza, a agricultura e o futuro sustentável!
    </p>
</section>

<div id="quiz-container">

    <div class="progress">
        <div class="progress-bar" id="progress-bar"></div>
    </div>

    <h2 id="question"></h2>

    <div id="options"></div>

    <div id="feedback"></div>

    <div id="score">
        Pontos: <span id="points">0</span>
    </div>

    <button id="nextBtn">Próxima Pergunta</button>

</div>

<footer>
    Projeto Agrinho 2026 - Apicultura e Sustentabilidade
</footer>

<script>

const questions = [

{
question:"Qual é a principal função das abelhas na natureza?",
options:[
"Produzir cera",
"Polinizar plantas",
"Construir colmeias",
"Produzir água"
],
answer:1,
fact:"As abelhas são fundamentais para a polinização de diversas culturas agrícolas."
},

{
question:"Quem é responsável por colocar os ovos na colmeia?",
options:[
"Operária",
"Zangão",
"Rainha",
"Apicultor"
],
answer:2,
fact:"A rainha é a única fêmea fértil da colmeia."
},

{
question:"O que as abelhas coletam das flores?",
options:[
"Néctar e pólen",
"Água salgada",
"Areia",
"Folhas secas"
],
answer:0,
fact:"O néctar é usado para produzir mel e o pólen ajuda na alimentação da colmeia."
},

{
question:"Qual alimento é produzido pelas abelhas?",
options:[
"Leite",
"Mel",
"Queijo",
"Farinha"
],
answer:1,
fact:"O mel é produzido a partir do néctar coletado das flores."
},

{
question:"O trabalho das abelhas ajuda diretamente na produção de:",
options:[
"Computadores",
"Automóveis",
"Alimentos",
"Combustível"
],
answer:2,
fact:"Muitas frutas e vegetais dependem da polinização."
},

{
question:"Como podemos ajudar a proteger as abelhas?",
options:[
"Destruindo flores",
"Plantando flores",
"Queimando áreas verdes",
"Poluindo rios"
],
answer:1,
fact:"Plantar flores ajuda a fornecer alimento para as abelhas."
},

{
question:"Quem cuida das colmeias?",
options:[
"Apicultor",
"Professor",
"Mecânico",
"Pescador"
],
answer:0,
fact:"O apicultor é o profissional responsável pela criação de abelhas."
},

{
question:"As abelhas contribuem para:",
options:[
"Redução da biodiversidade",
"A extinção das plantas",
"A biodiversidade",
"A poluição"
],
answer:2,
fact:"As abelhas ajudam na reprodução de muitas espécies vegetais."
},

{
question:"Qual destes produtos também pode ser obtido das abelhas?",
options:[
"Própolis",
"Plástico",
"Cimento",
"Vidro"
],
answer:0,
fact:"A própolis é utilizada em produtos medicinais e naturais."
},

{
question:"Por que as abelhas são chamadas de guardiãs da vida?",
options:[
"Porque fazem barulho",
"Porque vivem muito",
"Porque ajudam na produção de alimentos e na natureza",
"Porque voam rápido"
],
answer:2,
fact:"Sem as abelhas, muitas plantas teriam dificuldades para se reproduzir."
}

];

let currentQuestion = 0;
let score = 0;

const questionElement = document.getElementById("question");
const optionsElement = document.getElementById("options");
const feedbackElement = document.getElementById("feedback");
const pointsElement = document.getElementById("points");
const nextBtn = document.getElementById("nextBtn");
const progressBar = document.getElementById("progress-bar");

function loadQuestion(){

feedbackElement.innerHTML="";
nextBtn.style.display="none";

let q = questions[currentQuestion];

questionElement.innerHTML = q.question;

optionsElement.innerHTML="";

q.options.forEach((option,index)=>{

const button = document.createElement("button");

button.innerHTML = option;
button.classList.add("option");

button.onclick = () => checkAnswer(index);

optionsElement.appendChild(button);

});

progressBar.style.width =
((currentQuestion)/questions.length)*100 + "%";
}

function checkAnswer(selected){

let correct = questions[currentQuestion].answer;

const buttons =
document.querySelectorAll(".option");

buttons.forEach(btn=>btn.disabled=true);

if(selected === correct){

feedbackElement.innerHTML =
"✅ Correto!<br><br>" +
questions[currentQuestion].fact;

feedbackElement.style.color="green";

score += 10;
pointsElement.innerHTML = score;

}else{

feedbackElement.innerHTML =
"❌ Resposta incorreta.<br><br>" +
questions[currentQuestion].fact;

feedbackElement.style.color="red";
}

nextBtn.style.display="inline-block";
}

nextBtn.addEventListener("click",()=>{

currentQuestion++;

if(currentQuestion < questions.length){

loadQuestion();

}else{

showResult();

}

});

function showResult(){

progressBar.style.width="100%";

let medalha="";

if(score >= 90){
medalha="🥇 Medalha de Ouro";
}
else if(score >= 70){
medalha="🥈 Medalha de Prata";
}
else{
medalha="🥉 Medalha de Bronze";
}

document.getElementById("quiz-container").innerHTML=`

<h2>🏆 Parabéns!</h2>

<br>

<h3>Você concluiu o Quiz das Abelhas!</h3>

<br>

<p><strong>Pontuação Final:</strong> ${score} pontos</p>

<br>

<h2>${medalha}</h2>

<br>

<p>
Você aprendeu sobre a importância das abelhas para a agricultura,
a biodiversidade e o futuro sustentável.
</p>

<br>

<button onclick="location.reload()"
style="
padding:15px;
border:none;
border-radius:10px;
background:#FFD700;
font-size:18px;
cursor:pointer;
">
Jogar Novamente
</button>

`;
}

loadQuestion();

</script>

</body>
</html>
