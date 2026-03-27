# Project-
For my information technology unit project 
. index.html (HOME)
HTML
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Muriungi Christine | Portfolio</title>
<link rel="stylesheet" href="css/style.css">
</head>

<body>

<header>
  <h2 class="logo">Christine</h2>
  <nav>
    <a href="index.html" class="active">Home</a>
    <a href="about.html">About</a>
    <a href="projects.html">Projects</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="hero">
  <h1>Hi, I'm <span>Muriungi Christine</span></h1>
  <p class="subtitle">Food Science & Technology Student</p>
  <p class="desc">
    Passionate about Food Safety, Hygiene Practices, Quality Control and Assurance
  </p>

  <div class="buttons">
    <a href="projects.html" class="btn">View My Projects</a>
    <a href="contact.html" class="btn-outline">Get In Touch</a>
  </div>
</section>

<footer>
  <p>© 2026 Muriungi Christine</p>
</footer>

</body>
</html>
📁 2. about.html
HTML
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>About | Christine</title>
<link rel="stylesheet" href="css/style.css">
</head>

<body>

<header>
  <h2 class="logo">Christine</h2>
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html" class="active">About</a>
    <a href="projects.html">Projects</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="content">
  <h1>About Me</h1>

  <p>
    I am a dedicated Food Science and Technology student at Jomo Kenyatta University of Agriculture and Technology (JKUAT).
    I have a strong interest in food safety, hygiene practices, and quality assurance systems.
  </p>

  <h2>Skills</h2>
  <ul class="skills">
    <li>Food Safety & Hygiene</li>
    <li>Quality Control & Assurance</li>
    <li>Laboratory Analysis</li>
    <li>HTML & CSS</li>
  </ul>

  <h2>Education</h2>
  <table>
    <tr>
      <th>Institution</th>
      <th>Course</th>
    </tr>
    <tr>
      <td>JKUAT</td>
      <td>BSc Food Science & Technology</td>
    </tr>
  </table>
</section>

<footer>
  <p>© 2026 Muriungi Christine</p>
</footer>

</body>
</html>
📁 3. projects.html
HTML
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Projects | Christine</title>
<link rel="stylesheet" href="css/style.css">
</head>

<body>

<header>
  <h2 class="logo">Christine</h2>
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="projects.html" class="active">Projects</a>
    <a href="contact.html">Contact</a>
  </nav>
</header>

<section class="content">
  <h1>My Projects</h1>

  <div class="projects">

    <div class="card">
      <h3>Food Safety Research</h3>
      <p>Analysis of hygiene practices in food handling environments.</p>
    </div>

    <div class="card">
      <h3>Water Quality Study</h3>
      <p>Research on water sources in Nairobi and Kisumu.</p>
    </div>

    <div class="card">
      <h3>Portfolio Website</h3>
      <p>Personal responsive website built using HTML & CSS.</p>
    </div>

  </div>
</section>

<footer>
  <p>© 2026 Muriungi Christine</p>
</footer>

</body>
</html>
📁 4. contact.html
HTML
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Contact | Christine</title>
<link rel="stylesheet" href="css/style.css">
</head>

<body>

<header>
  <h2 class="logo">Christine</h2>
  <nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="projects.html">Projects</a>
    <a href="contact.html" class="active">Contact</a>
  </nav>
</header>

<section class="content">
  <h1>Contact Me</h1>

  <form class="form">
    <input type="text" placeholder="Your Name" required>
    <input type="email" placeholder="Your Email" required>
    <input type="text" placeholder="Subject">
    <textarea placeholder="Message"></textarea>
    <button type="submit">Send Message</button>
  </form>
</section>

<footer>
  <p>© 2026 Muriungi Christine</p>
</footer>

</body>
</html>
🎨 5. css/style.css (FULL DESIGN ✨)
CSS
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #f8fafc;
}

/* HEADER */
header {
  display: flex;
  justify-content: space-between;
  padding: 15px 30px;
  background: #0f766e;
  color: white;
  position: sticky;
  top: 0;
}

.logo {
  font-weight: bold;
}

nav a {
  margin: 0 10px;
  color: white;
  text-decoration: none;
}

nav a.active {
  border-bottom: 2px solid #facc15;
}

/* HERO */
.hero {
  text-align: center;
  padding: 100px 20px;
  background: linear-gradient(to right, #0f766e, #14b8a6);
  color: white;
}

.hero h1 {
  font-size: 2.5rem;
}

.hero span {
  color: #facc15;
}

.subtitle {
  margin-top: 10px;
  font-weight: bold;
}

.desc {
  margin-top: 10px;
}

/* BUTTONS */
.buttons {
  margin-top: 25px;
}

.btn {
  background: #facc15;
  padding: 12px 25px;
  border-radius: 25px;
  text-decoration: none;
  color: black;
  margin-right: 10px;
}

.btn-outline {
  border: 2px solid white;
  padding: 12px 25px;
  border-radius: 25px;
  text-decoration: none;
  color: white;
}

/* CONTENT */
.content {
  padding: 50px 20px;
  text-align: center;
}

/* SKILLS */
.skills {
  list-style: none;
  margin: 20px 0;
}

.skills li {
  margin: 5px 0;
}

/* TABLE */
table {
  margin: auto;
  margin-top: 15px;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #ccc;
  padding: 10px 15px;
}

/* PROJECTS */
.projects {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.card {
  background: white;
  padding: 20px;
  margin: 15px;
  width: 260px;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

/* FORM */
.form {
  max-width: 400px;
  margin: auto;
}

.form input,
.form textarea {
  width: 100%;
  margin: 10px 0;
  padding: 10px;
}

button {
  background: #0f766e;
  color: white;
  padding: 10px;
  border: none;
}

/* FOOTER */
footer {
  text-align: center;
  padding: 15px;
  background: #0f766e;
  color: white;
  margin-top: 40px;
}