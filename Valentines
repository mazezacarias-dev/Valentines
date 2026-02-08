<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Be My Valentine 💖</title>

<style>

body{
  margin:0;
  height:100vh;
  display:flex;
  justify-content:center;
  align-items:center;
  font-family:'Segoe UI',sans-serif;
  background:linear-gradient(to top,#ff9a9e,#fad0c4);
  overflow:hidden;
}

/* Main Card */
.container{
  background:rgba(255,255,255,0.9);
  padding:30px;
  width:360px;
  text-align:center;
  border-radius:20px;
  box-shadow:0 10px 25px rgba(0,0,0,0.2);
  position:relative;
}

/* Title */
h1{
  color:#ff4d6d;
}

/* Envelope */
.envelope{
  font-size:70px;
  animation:shake 1s infinite;
}

@keyframes shake{
  0%{transform:rotate(0)}
  25%{transform:rotate(3deg)}
  50%{transform:rotate(0)}
  75%{transform:rotate(-3deg)}
  100%{transform:rotate(0)}
}

/* Buttons */
.buttons{
  margin-top:20px;
  position:relative;
  height:120px;
}

button{
  padding:12px 25px;
  border:none;
  border-radius:25px;
  font-size:16px;
  cursor:pointer;
}

/* YES */
#yes{
  background:#ff4d6d;
  color:white;
}

/* NO */
#no{
  background:#ccc;
  color:#333;
  position:absolute;
}

/* Final Screen */
#final{
  display:none;
  text-align:center;
}

/* Emoji Face */
.face{
  width:140px;
  height:140px;
  background:#ffd21f;
  border-radius:50%;
  margin:0 auto 15px;
  display:flex;
  justify-content:center;
  align-items:center;
  font-size:70px;
}

/* Love Text */
.love-text{
  font-size:22px;
  color:#ff4d6d;
  font-weight:bold;
}

/* Message */
#msg{
  margin-top:10px;
  color:#555;
  font-size:16px;
}

</style>
</head>

<body>

<div class="container">

  <!-- First Screen -->
  <div id="question">

    <div class="envelope">💌</div>

    <h1>Will You Be My Valentine? 💖</h1>

    <div class="buttons">
      <button id="yes">Yes 💕</button>
      <button id="no">No 😢</button>
    </div>

  </div>


  <!-- Final Screen -->
  <div id="final">

    <div class="face">😊</div>

    <div class="love-text">
      I Love You Babii 💖
    </div>

    <p id="msg"></p>

  </div>

</div>


<script>

const noBtn = document.getElementById("no");
const yesBtn = document.getElementById("yes");

const question = document.getElementById("question");
const final = document.getElementById("final");

const msg = document.getElementById("msg");
const container = document.querySelector(".container");


/* Wholesome Messages */
const messages = [

  "Thank you for choosing me every day 💕",
  "You are my favorite person in this world 😘",
  "With you, life feels complete 💖",
  "I’m so lucky to have you, my love 💫",
  "Every moment with you is special 🥰",
  "You make my heart smile every day 💓",
  "Forever thankful for you, babii 💘"

];

let index = 0;


/* NO Button Runs */
noBtn.addEventListener("mouseover", moveNo);
noBtn.addEventListener("click", moveNo);

function moveNo(){

  const maxX = container.clientWidth - noBtn.offsetWidth;
  const maxY = container.clientHeight - noBtn.offsetHeight;

  const x = Math.random() * maxX;
  const y = Math.random() * maxY;

  noBtn.style.left = x + "px";
  noBtn.style.top = y + "px";
}


/* YES Button */
yesBtn.addEventListener("click", () => {

  question.style.display = "none";
  final.style.display = "block";

  // Show first message
  msg.textContent = messages[0];

  // Change message every 2 seconds
  setInterval(() => {

    index++;

    if(index >= messages.length){
      index = 0;
    }

    msg.textContent = messages[index];

  }, 2000);

});

</script>

</body>
</html>
