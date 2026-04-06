# manuu.html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Birthday Surprise 🎁</title>

<style>
body {
  margin: 0;
  padding: 0;
  background: linear-gradient(135deg, #ff9a9e, #fad0c4);
  font-family: Arial, sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  flex-direction: column;
  overflow: hidden;
}

h1 {
  color: white;
  margin-bottom: 20px;
  text-align: center;
}

.box {
  width: 230px;
  height: 230px;
  background: #ff4d6d;
  border-radius: 15px;
  position: relative;
  cursor: pointer;
  display: flex;
  justify-content: center;
  align-items: center;
  color: white;
  font-size: 26px;
  transition: 0.4s;
}

.box:hover {
  transform: scale(1.08);
}

.opened {
  background: #6a4c93;
  transform: rotate(6deg) scale(1.12);
}

.box:before {
  content: "";
  position: absolute;
  width: 100%;
  height: 20px;
  background: white;
  top: 50%;
  transform: translateY(-50%);
}

.box:after {
  content: "";
  position: absolute;
  width: 20px;
  height: 100%;
  background: white;
  left: 50%;
  transform: translateX(-50%);
}

.message {
  display: none;
  margin-top: 25px;
  color: white;
  font-size: 18px;
  text-align: center;
  max-width: 320px;
  line-height: 1.6;
}

.show {
  display: block;
  animation: fadeIn 1s ease;
}

.final-text {
  font-size: 22px;
  font-weight: bold;
  color: #fff;
  margin-top: 10px;
  animation: glow 1s infinite alternate;
}

@keyframes glow {
  from { text-shadow: 0 0 5px #fff; }
  to { text-shadow: 0 0 20px #fff; }
}

@keyframes fadeIn {
  from {opacity: 0; transform: translateY(25px);}
  to {opacity: 1; transform: translateY(0);}
}

.confetti {
  position: absolute;
  width: 8px;
  height: 8px;
  background: white;
  top: -10px;
  animation: fall linear infinite;
}

@keyframes fall {
  to { transform: translateY(100vh); }
}
</style>
</head>

<body>

<h1>🎉 Tap the Gift 🎁</h1>

<div class="box" id="box" onclick="openBox()">🎁</div>

<div class="message" id="msg"></div>

<script>
let messages = [
"Happy Birthday 🎂<br>Aaj ka din special hai… kyunki aap is duniya me aayi 🙂",
"Allah aapko hamesha khush rakhe 🤍<br>Aur aapki har dua qubool ho ✨",
"Aapka smile na… sach me mood acha kar deta hai 😊",
"Aap simple ho… par wahi aapko special banata hai 💫",
"Apna khayal rakha karo… aap important ho 🙂",
"Mujhe acha lagta hai aapse baat karna… bilkul natural sa feel hota hai 😌",
"Once again Happy Birthday 🎉<br>Aaj ka din enjoy karo full 😄<br>🍰 Cake ka piece pending hai!"
];

let index = 0;

function openBox() {
  let msgDiv = document.getElementById("msg");
  let box = document.getElementById("box");

  box.classList.add("opened");

  if (index < messages.length) {
    msgDiv.innerHTML = messages[index];
    msgDiv.classList.add("show");
    index++;

    if(index === messages.length){
      startConfetti();
    }

  } else {
    msgDiv.innerHTML = `
      <div class="final-text">
        🎉 Happy Birthday Mantasha 🎉
      </div>
      <br>Bas itna hi 😄<br>Ab reply do 🎁
    `;
  }
}

function startConfetti() {
  for (let i = 0; i < 40; i++) {
    let conf = document.createElement("div");
    conf.classList.add("confetti");

    conf.style.left = Math.random() * 100 + "vw";
    conf.style.animationDuration = (Math.random() * 3 + 2) + "s";

    document.body.appendChild(conf);
  }
}
</script>

</body>
</html>
