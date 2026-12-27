
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ansh Education Hub | Free Study Material</title>
<meta name="description" content="Ansh Education Hub - Free study notes, quizzes and learning resources for students.">

<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f7ff;
  color: #172554;
}
header {
  background: white;
  padding: 18px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 2px 10px #00000010;
}
.logo { font-size: 23px; font-weight: bold; color: #2563eb; }
nav a {
  text-decoration: none;
  color: #172554;
  margin-left: 18px;
  font-weight: bold;
}
.hero {
  text-align: center;
  padding: 85px 20px;
  background: linear-gradient(135deg,#dbeafe,#eff6ff);
}
.hero h1 { font-size: 42px; margin-bottom: 12px; }
.hero p { color: #475569; font-size: 17px; }
button {
  background: #2563eb;
  color: white;
  border: 0;
  padding: 12px 20px;
  border-radius: 8px;
  cursor: pointer;
  font-size: 15px;
}
section { padding: 45px 7%; }
h2 { text-align: center; }
.search {
  display: block;
  margin: 20px auto;
  width: 100%;
  max-width: 450px;
  padding: 14px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 16px;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(210px,1fr));
  gap: 18px;
}
.card {
  background: white;
  padding: 23px;
  border-radius: 12px;
  box-shadow: 0 4px 15px #00000008;
}
.card h3 { color: #2563eb; }
.notes {
  display: none;
  margin-top: 12px;
  color: #475569;
  line-height: 1.6;
}
.quiz-box {
  background: grey;
  max-width: 600px;
  margin: auto;
  padding: 25px;
  border-radius: 12px;
}
.quiz-box label { display: block; margin: 12px 0; }
footer {
  background: #172554;
  color: white;
  text-align: center;
  padding: 25px;
}
@media(max-width:600px) {
  header { flex-direction: column; gap: 15px; }
  nav a { margin: 0 7px; font-size: 13px; }
  .hero h1 { font-size: 31px; }
}
</style>
</head>

<body>

<header>
  <div class="logo">ANSH EDUCATION</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#classes">Classes</a>
    <a href="#quiz">Quiz</a>
  </nav>
</header>

<div class="hero" id="home">
  <h1>Welcome to Ansh Education Hub</h1>
  <p>Learn More. Practice More. Achieve More.</p>
  <p>Free learning resources for students.</p>
  <a href="#classes"><button>Explore Classes</button></a>
</div>

<section id="classes">
  <h2>Explore Study Material</h2>
  <input class="search" id="search"
    placeholder="Search Maths, Science, English..."
    oninput="searchNotes()">

  <div class="grid" id="notesGrid">

    <div class="card">
      <h3>Mathematics</h3>
      <p>Basic maths learning notes.</p>
      <button onclick="showNotes(0)">Read Notes</button>
      <div class="notes">
        Mathematics is the study of numbers, shapes and patterns.
        Practice addition, subtraction, multiplication and division.
      </div>
    </div>

    <div class="card">
      <h3>Science</h3>
      <p>Explore the world of science.</p>
      <button onclick="showNotes(1)">Read Notes</button>
      <div class="notes">
        Science helps us understand nature.
        Plants make food through photosynthesis.
      </div>
    </div>

    <div class="card">
      <h3>English</h3>
      <p>Improve your English skills.</p>
      <button onclick="showNotes(2)">Read Notes</button>
      <div class="notes">
        A noun is the name of a person, place, animal or thing.
        Example: Ansh, school, dog and book.
      </div>
    </div>

    <div class="card">
      <h3>Hindi</h3>
      <p>Hindi language and grammar.</p>
      <button onclick="showNotes(3)">Read Notes</button>
      <div class="notes">
        भाषा विचारों को व्यक्त करने का माध्यम है।
        हिंदी भारत की प्रमुख भाषाओं में से एक है।
      </div>
    </div>

    <div class="card">
      <h3>Social Science</h3>
      <p>Learn history and geography.</p>
      <button onclick="showNotes(4)">Read Notes</button>
      <div class="notes">
        Social Science helps us understand society,
        history, geography and civics.
      </div>
    </div>

  </div>
</section>

<section id="quiz">
  <h2>Practice Quiz</h2>
  <div class="quiz-box">
    <p><b>1. What is 5 + 5?</b></p>
    <label><input type="radio" name="q1" value="10"> 10</label>
    <label><input type="radio" name="q1" value="15"> 15</label>

    <p><b>2. Which part of a plant makes food?</b></p>
    <label><input type="radio" name="q2" value="leaves"> Leaves</label>
    <label><input type="radio" name="q2" value="root"> Root</label>

    <p><b>3. What is the plural of Book?</b></p>
    <label><input type="radio" name="q3" value="books"> Books</label>
    <label><input type="radio" name="q3" value="bookes"> Bookes</label>

    <button onclick="checkQuiz()">Submit Quiz</button>
    <p id="result"></p>
  </div>
</section>

<section id="about">
  <h2>About Us</h2>
  <p style="text-align:center">
    Ansh Education Hub is a student learning website
    created to make education simple and accessible.
  </p>
</section>

<footer>
  <p>© 2026 Ansh Education Hub</p>
  <p>Learn Something New Every Day!</p>
</footer>

<script>
function showNotes(index) {
  const notes = document.querySelectorAll(".notes");
  notes[index].style.display =
    notes[index].style.display === "block" ? "none" : "block";
}

function searchNotes() {
  const value = document.getElementById("search").value.toLowerCase();
  document.querySelectorAll("#notesGrid .card").forEach(card => {
    card.style.display = card.innerText.toLowerCase().includes(value)
      ? "block" : "none";
  });
}

function checkQuiz() {
  let score = 0;
  if(document.querySelector('input[name="q1"]:checked')?.value === "10") score++;
  if(document.querySelector('input[name="q2"]:checked')?.value === "leaves") score++;
  if(document.querySelector('input[name="q3"]:checked')?.value === "books") score++;

  document.getElementById("result").innerText =
    "Your score: " + score + " / 3";
}
</script>

</body>
</html>


