# Valentine-
Hairtaishuu hairaa 
<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<title>Билгүүндээ 💖</title>
<style>
body{
  margin:0;
  overflow:hidden;
  background: linear-gradient(135deg,#ffd6e7,#ffeef5);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  font-family: 'Segoe UI', sans-serif;
}

.card{
  background:white;
  padding:50px;
  border-radius:25px;
  text-align:center;
  box-shadow:0 15px 40px rgba(0,0,0,0.15);
  position:relative;
  z-index:2;
}

h2{
  color:#ff4d88;
  font-size:26px;
}

button{
  padding:12px 25px;
  margin:15px;
  border:none;
  border-radius:30px;
  cursor:pointer;
  font-size:18px;
  transition:0.3s;
}

.yes{
  background:#ff4d88;
  color:white;
}

.no{
  background:#ddd;
  position:absolute;
}

.heart{
  position:fixed;
  top:-20px;
  font-size:20px;
  animation: fall linear forwards;
}

.bambaruush{
  position:absolute;
  width:60px;
  cursor:pointer;
  transition: 0.5s;
}

@keyframes fall{
  to{
    transform: translateY(110vh);
    opacity:0;
  }
}
</style>
</head>

<body>

<div class="card">
  <h2>Билгүүнээ, миний валентин болох уу? 💕</h2>
  <button class="yes" onclick="startHearts()">Тийм 💖</button>
  <button class="no" id="noBtn">Үгүй</button>
</div>

<img src="https://i.imgur.com/8qf9H9x.png" class="bambaruush" id="cat" style="top:300px; left:200px;">

<script>
const noBtn = document.getElementById("noBtn");
const cat = document.getElementById("cat");

// Үгүй товч дээр hover хийхэд bambaruush зугтана
noBtn.addEventListener("mouseover", () => {
  cat.style.top = Math.random()*400 + "px";
  cat.style.left = Math.random()*300 + "px";
});

// Тийм товч дарвал зүрх унадаг
function startHearts(){
  for(let i=0;i<80;i++){
    let heart = document.createElement("div");
    heart.className="heart";
    heart.innerHTML="💖";
    heart.style.left=Math.random()*100+"vw";
    heart.style.animationDuration=(Math.random()*3+2)+"s";
    document.body.appendChild(heart);

    setTimeout(()=>{
      heart.remove();
    },5000);
  }
}

</script>

</body>
</html>
