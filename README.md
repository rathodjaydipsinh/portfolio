# portfolio
[data_science_portfolio_website.html](https://github.com/user-attachments/files/26435729/data_science_portfolio_website.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jaydipsinh Rathod | Premium Portfolio</title>
<script src="https://cdn.tailwindcss.com"></script>
<script src="https://unpkg.com/scrollreveal"></script>
<style>
  html { scroll-behavior: smooth; }
  body { font-family: 'Poppins', sans-serif; }
</style>
</head>

<body class="bg-gray-900 text-white">

<!-- Navbar -->
<nav class="fixed w-full bg-gray-900/80 backdrop-blur-lg flex justify-between p-5 z-50">
  <h1 class="font-bold text-xl">RJ</h1>
  <div class="space-x-6">
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </div>
</nav>

<!-- Hero -->
<section class="h-screen flex flex-col justify-center items-center text-center px-4">
  <h1 class="text-5xl md:text-6xl font-bold mb-4">
    Hi, I'm <span class="text-blue-500">Jaydipsinh</span>
  </h1>
  <p id="typing" class="text-xl text-gray-400 mb-6"></p>

  <div class="flex gap-4">
    <a href="Jaydispinh_Rathod_Resume.pdf" download class="bg-blue-600 px-6 py-2 rounded-lg hover:bg-blue-700">Resume</a>
    <a href="#projects" class="border px-6 py-2 rounded-lg hover:bg-white hover:text-black">Projects</a>
  </div>
</section>

<!-- About -->
<section id="about" class="p-10 max-w-4xl mx-auto text-center">
  <h2 class="text-3xl font-bold mb-4">About Me</h2>
  <p class="text-gray-400">
    Data Science professional skilled in Python, SQL, and Machine Learning. I build intelligent systems and transform raw data into meaningful insights.
  </p>
</section>

<!-- Skills -->
<section class="p-10 bg-gray-800 text-center">
  <h2 class="text-3xl font-bold mb-6">Skills</h2>
  <div class="flex flex-wrap justify-center gap-4">
    <span class="bg-gray-700 px-4 py-2 rounded">Python</span>
    <span class="bg-gray-700 px-4 py-2 rounded">SQL</span>
    <span class="bg-gray-700 px-4 py-2 rounded">Machine Learning</span>
    <span class="bg-gray-700 px-4 py-2 rounded">Power BI</span>
  </div>
</section>

<!-- Projects -->
<section id="projects" class="p-10">
  <h2 class="text-3xl font-bold text-center mb-8">Projects</h2>

  <div class="grid md:grid-cols-3 gap-6">

    <div class="bg-gray-800 p-5 rounded-xl hover:scale-105 hover:shadow-xl transition">
      <h3 class="font-bold text-lg">Hotel Cancellation Prediction</h3>
      <p class="text-gray-400 text-sm">Random Forest ML model</p>
    </div>

    <div class="bg-gray-800 p-5 rounded-xl hover:scale-105 hover:shadow-xl transition">
      <h3 class="font-bold text-lg">Airline Satisfaction</h3>
      <p class="text-gray-400 text-sm">Decision Tree Classification</p>
    </div>

    <div class="bg-gray-800 p-5 rounded-xl hover:scale-105 hover:shadow-xl transition">
      <h3 class="font-bold text-lg">Retail Dashboard</h3>
      <p class="text-gray-400 text-sm">Tableau Visualization</p>
    </div>

  </div>
</section>

<!-- Contact -->
<section id="contact" class="p-10 bg-gray-800 text-center">
  <h2 class="text-3xl font-bold mb-4">Contact</h2>
  <p class="text-gray-400">📧 rathodjaydipsinh5351@gmail.com</p>
  <p class="text-gray-400">🔗 linkedin.com/in/rathod-jaydipsinh-429a14349</p>

  <form action="https://formspree.io/f/yourformid" method="POST" class="mt-6 max-w-md mx-auto">
    <input type="text" placeholder="Name" class="w-full p-2 mb-3 rounded text-black" required>
    <input type="email" placeholder="Email" class="w-full p-2 mb-3 rounded text-black" required>
    <textarea placeholder="Message" class="w-full p-2 mb-3 rounded text-black" required></textarea>
    <button class="bg-blue-600 px-4 py-2 rounded">Send</button>
  </form>
</section>

<footer class="text-center p-5 text-gray-500">
  © 2026 Jaydipsinh Rathod
</footer>

<!-- Typing Animation -->
<script>
const text = ["Data Scientist", "ML Engineer", "Data Analyst"];
let i = 0, j = 0, current = "", isDeleting = false;

function type() {
  current = text[i];
  document.getElementById("typing").textContent = current.substring(0, j);

  if (!isDeleting && j < current.length) {
    j++;
    setTimeout(type, 100);
  } else if (isDeleting && j > 0) {
    j--;
    setTimeout(type, 50);
  } else {
    isDeleting = !isDeleting;
    if (!isDeleting) i = (i + 1) % text.length;
    setTimeout(type, 800);
  }
}

type();
</script>

<!-- Scroll Animations -->
<script>
ScrollReveal().reveal('section', { delay: 200, distance: '50px', origin: 'bottom', duration: 800 });
</script>

</body>
</html>
[Jaydispinh Rathod CV.pdf](https://github.com/user-attachments/files/26435751/Jaydispinh.Rathod.CV.pdf)
