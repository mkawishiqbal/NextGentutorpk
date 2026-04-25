# NextGentutorpk
Educational Website
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NextGen Tutors | Elite Academy</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&family=Orbitron:wght@700&display=swap" rel="stylesheet">

<style>
body{
  margin:0;
  font-family:'Poppins',sans-serif;
  background:#0b1220;
  color:white;
}

/* NAV */
nav{
  display:flex;
  justify-content:space-between;
  padding:15px 25px;
  background:#0f172a;
}

.logo{
  display:flex;
  align-items:center;
  gap:10px;
}

.logo-box{
  background:linear-gradient(45deg,#10b981,#3b82f6,#8b5cf6);
  padding:10px;
  border-radius:10px;
  font-family:'Orbitron';
}

/* BUTTON */
.btn{
  background:linear-gradient(45deg,#10b981,#3b82f6,#8b5cf6);
  padding:12px 22px;
  color:white;
  border-radius:10px;
  text-decoration:none;
  display:inline-block;
  margin:5px;
  transition:0.3s;
}

.btn:hover{transform:scale(1.07);}

/* HERO */
.hero{
  text-align:center;
  padding:100px 20px;
  background:linear-gradient(135deg,#1e293b,#3b82f6,#10b981);
}

/* GRID */
.grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
  gap:15px;
  padding:20px;
}

/* 🎨 COLORFUL COURSE BUTTONS */
.card{
  padding:20px;
  border-radius:12px;
  cursor:pointer;
  transition:0.3s;
  color:white;
  font-weight:600;
  text-align:center;
}

.card:nth-child(1){
  background:linear-gradient(45deg,#3b82f6,#06b6d4);
}
.card:nth-child(2){
  background:linear-gradient(45deg,#10b981,#22c55e);
}
.card:nth-child(3){
  background:linear-gradient(45deg,#f59e0b,#f97316);
}
.card:nth-child(4){
  background:linear-gradient(45deg,#8b5cf6,#ec4899);
}

.card:hover{
  transform:scale(1.08);
  box-shadow:0 15px 30px rgba(0,0,0,0.4);
}

/* MODAL PAGE */
#page{
  display:none;
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background:url('https://images.unsplash.com/photo-1503676260728-1c00da094a0b') center/cover;
  justify-content:center;
  align-items:center;
}

.window{
  background:rgba(0,0,0,0.9);
  padding:30px;
  border-radius:15px;
  max-width:600px;
  text-align:center;
}

/* INFO PAGE */
#infoPage{
  display:none;
  position:fixed;
  top:0;
  left:0;
  width:100%;
  height:100%;
  background:#0b1220;
  justify-content:center;
  align-items:center;
}

/* WHATSAPP */
.whatsapp{
  position:fixed;
  bottom:20px;
  right:20px;
  background:#10b981;
  padding:15px;
  border-radius:50%;
}
</style>
</head>

<body>

<nav>
  <div class="logo">
    <div class="logo-box">NG</div>
    <h3>NextGen Tutors</h3>
  </div>

  <div>
    <a class="btn" href="https://forms.gle/hUoKq7kt4v5Fxzfu5">Enroll</a>
    <a class="btn" onclick="openInfo()">Info</a>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <h1>NextGen Tutors — Shaping Future Excellence</h1>
  <p>IGCSE • O Level • A Level Coaching</p>

  <a class="btn" href="https://forms.gle/hUoKq7kt4v5Fxzfu5">
    Start Admission
  </a>
</section>

<!-- 🎨 COURSES -->
<div class="grid">

<div class="card" onclick="openPage('Mathematics','Master algebra, problem-solving and exam techniques.')">
📘 Mathematics
</div>

<div class="card" onclick="openPage('Physics','Understand motion, electricity and real-world concepts.')">
⚡ Physics
</div>

<div class="card" onclick="openPage('English','Improve grammar, writing and communication skills.')">
📝 English
</div>

<div class="card" onclick="openPage('Board Courses','Complete IGCSE, O Level & A Level preparation.')">
🎓 Board Courses
</div>

</div>

<!-- SUBJECT MODAL -->
<div id="page">
  <div class="window">
    <h2 id="title"></h2>
    <p id="text"></p>
    <button class="btn" onclick="closePage()">Close</button>
  </div>
</div>

<!-- INFO PAGE -->
<div id="infoPage">
  <div class="window">

<h2>About NextGen Tutors</h2>

<p>
NextGen Tutors is a premium academic platform providing high-quality education 
for IGCSE, O Level, and A Level students.
</p>

<p>
📍 <b>Home Tuition:</b> Available in <span style="color:#10b981;">Chakwal</span>, expanding soon.
</p>

<p>
🌍 <b>Online Classes:</b> Available worldwide.
</p>

<p>
📞 +92 319 1735976<br>
📧 nextgentutors@gmail.com
</p>

<button class="btn" onclick="closeInfo()">Close</button>

  </div>
</div>

<a class="whatsapp" href="https://wa.me/923191735976">💬</a>

<script>
function openPage(title,text){
  document.getElementById("page").style.display="flex";
  document.getElementById("title").innerText=title;
  document.getElementById("text").innerText=text;
}

function closePage(){
  document.getElementById("page").style.display="none";
}

function openInfo(){
  document.getElementById("infoPage").style.display="flex";
}

function closeInfo(){
  document.getElementById("infoPage").style.display="none";
}
</script>

</body>
</html>
