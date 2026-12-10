# My-love
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Kanar ❤️</title>

<style>
* { box-sizing: border-box; }

body {
  margin: 0;
  min-height: 100vh;
  background: #050005;
  color: #ff9bea;
  font-family: Georgia, serif;
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  overflow: hidden;
}

.container {
  padding: 20px;
  z-index: 2;
}

h1 {
  font-size: clamp(38px, 10vw, 65px);
  text-shadow: 0 0 15px #ff00aa, 0 0 35px #ff00aa;
  animation: glow 2s infinite alternate;
}

h2 {
  color: white;
  font-size: 25px;
}

p {
  font-size: 20px;
  color: #ffc6ed;
}

.heart {
  position: absolute;
  bottom: -50px;
  animation: float 8s linear infinite;
}

@keyframes float {
  to {
    transform: translateY(-110vh) rotate(360deg);
    opacity: 0;
  }
}

@keyframes glow {
  from { opacity: .7; }
  to { opacity: 1; }
}

</style>
</head>

<body>

<div class="container">
  <h2>For Someone Special ❤️</h2>

  <h1>I LOVE YOU</h1>

  <h2>KANAR ❤️</h2>

  <p>You are my favorite person 💗</p>
  <p>Forever and always ❤️</p>
</div>

<script>
for(let i=0; i<40; i++) {
  let h = document.createElement("div");
  h.className = "heart";
  h.innerHTML = Math.random() > .5 ? "❤️" : "💗";
  h.style.left = Math.random()*100 + "vw";
  h.style.animationDelay = Math.random()*8 + "s";
  h.style.fontSize = (15+Math.random()*25) + "px";
  document.body.appendChild(h);
}
</script>

</body>
</html>
