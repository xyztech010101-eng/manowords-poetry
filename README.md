
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Manowords Poetry</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #faf7f0;
  color: #302b27;
  font-family: Georgia, serif;
  line-height: 1.7;
}

header {
  text-align: center;
  padding: 45px 15px;
  background: #47372d;
  color: #fff8ec;
}

header h1 {
  font-size: 38px;
  margin: 0;
}

header p {
  margin: 5px 0;
  color: #e5d4bd;
}

nav {
  background: #e9dfd0;
  padding: 12px;
  text-align: center;
  position: sticky;
  top: 0;
}

nav a {
  color: #47372d;
  text-decoration: none;
  margin: 0 12px;
  font-weight: bold;
}

main {
  max-width: 850px;
  margin: auto;
  padding: 25px 15px;
}

h2 {
  color: #684a36;
  text-align: center;
}

.intro {
  text-align: center;
  padding: 20px;
}

.search {
  width: 100%;
  padding: 13px;
  border: 1px solid #bba58c;
  border-radius: 8px;
  margin: 15px 0;
  font-size: 16px;
}

.categories {
  text-align: center;
  margin: 15px 0;
}

.categories button {
  background: #684a36;
  color: white;
  border: none;
  padding: 9px 16px;
  margin: 5px;
  border-radius: 20px;
  cursor: pointer;
}

.poem {
  background: white;
  padding: 20px;
  margin: 18px 0;
  border-radius: 10px;
  border-left: 4px solid #947357;
  box-shadow: 0 3px 10px #00000010;
}

.poem h3 {
  color: #684a36;
  margin-top: 0;
}

.poem-content {
  white-space: pre-line;
  display: none;
}

.poem.open .poem-content {
  display: block;
}

.read {
  color: #8a6242;
  cursor: pointer;
  font-weight: bold;
}

#about {
  text-align: center;
  padding: 35px 15px;
  background: #eee5d8;
  border-radius: 10px;
  margin-top: 40px;
}

footer {
  text-align: center;
  background: #47372d;
  color: white;
  padding: 20px;
  margin-top: 35px;
}

@media(max-width:500px) {
  header h1 {
    font-size: 30px;
  }

  nav a {
    margin: 0 6px;
    font-size: 14px;
  }
}
</style>
</head>

<body>

<header id="home">
  <h1>Manowords Poetry</h1>
  <p>Where words become feelings.</p>
  <p>A collection of thoughts, emotions and life.</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#poetry">My Poetry</a>
  <a href="#about">About</a>
</nav>

<main>

<section class="intro">
  <h2>Welcome to My Poetry World</h2>
  <p>
    Every word has a story.
    Every poem has an emotion.
    Welcome to my little world of words.
  </p>
</section>

<section id="poetry">
  <h2>My Poetry Collection</h2>

  <input
    class="search"
    type="text"
    id="search"
    placeholder="Search poetry..."
    oninput="showPoems()"
  >

  <div class="categories">
    <button onclick="filterPoems('All')">All</button>
    <button onclick="filterPoems('Nepali')">Nepali</button>
    <button onclick="filterPoems('Hindi')">Hindi</button>
    <button onclick="filterPoems('English')">English</button>
  </div>

  <div id="poemList"></div>
</section>

<section id="about">
  <h2>About the Poet</h2>
  <p>
    Welcome to Manowords Poetry.
    This is a personal collection of poems
    written with emotions, experiences and imagination.
  </p>
  <p>Thank you for reading my words.</p>
</section>

</main>

<footer>
  <p>© 2026 Manowords Poetry</p>
  <p>Words are temporary, emotions are eternal.</p>
</footer>

<script>

// ADD YOUR POEMS HERE
// Copy the example format to add more poems.

const poems = [
  {
    title: "My First Poem",
    language: "English",
    content: "Write your poem here.\n\nYou can write multiple lines."
  }

];

let selectedLanguage = "All";

function filterPoems(language) {
  selectedLanguage = language;
  showPoems();
}

function showPoems() {
  const list = document.getElementById("poemList");
  const search = document.getElementById("search").value.toLowerCase();

  list.innerHTML = "";

  const filtered = poems.filter(poem =>
    (selectedLanguage === "All" || poem.language === selectedLanguage) &&
    (poem.title.toLowerCase().includes(search) ||
     poem.content.toLowerCase().includes(search))
  );

  if (filtered.length === 0) {
    list.innerHTML = "<p style='text-align:center'>No poetry found.</p>";
    return;
  }

  filtered.forEach(poem => {
    const card = document.createElement("div");
    card.className = "poem";

    const title = document.createElement("h3");
    title.textContent = poem.title;

    const language = document.createElement("small");
    language.textContent = poem.language;

    const content = document.createElement("p");
    content.className = "poem-content";
    content.textContent = poem.content;

    const read = document.createElement("span");
    read.className = "read";
    read.textContent = "Read poem ↓";

    read.onclick = function() {
      card.classList.toggle("open");
      read.textContent = card.classList.contains("open")
        ? "Close poem ↑"
        : "Read poem ↓";
    };

    card.appendChild(title);
    card.appendChild(language);
    card.appendChild(content);
    card.appendChild(document.createElement("br"));
    card.appendChild(read);

    list.appendChild(card);
  });
}

showPoems();

</script>

</body>
</html>
