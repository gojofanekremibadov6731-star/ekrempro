
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EKREM | Portfolio</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    background: #050505;
    color: white;
    font-family: Arial, sans-serif;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    border-bottom: 1px solid #00d9ff;
}

nav h2 {
    font-size: 28px;
}

span {
    color: #00d9ff;
}

nav a {
    color: white;
    text-decoration: none;
    margin-left: 20px;
}

nav a:hover {
    color: #00d9ff;
}

header {
    text-align: center;
    padding: 130px 20px;
}

.welcome {
    color: #00d9ff;
    letter-spacing: 5px;
}

header h1 {
    font-size: 55px;
    margin: 25px 0;
}

header h1 span {
    text-shadow: 0 0 20px #00d9ff;
}

header h2 {
    color: #00d9ff;
    margin-bottom: 20px;
}

header p {
    line-height: 2;
}

.btn {
    display: inline-block;
    margin-top: 30px;
    padding: 13px 25px;
    color: #00d9ff;
    border: 1px solid #00d9ff;
    text-decoration: none;
    transition: 0.3s;
}

.btn:hover {
    background: #00d9ff;
    color: black;
    box-shadow: 0 0 25px #00d9ff;
}

section {
    padding: 70px 10%;
    text-align: center;
    border-top: 1px solid #151515;
}

section h2 {
    color: #00d9ff;
    margin-bottom: 30px;
}

section p {
    line-height: 2;
    margin: 10px;
}

section h3 {
    margin: 20px;
}

.skills {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
}

.skills div {
    border: 1px solid #00d9ff;
    padding: 25px 40px;
    color: #00d9ff;
    box-shadow: 0 0 10px #003b47;
}

.skills div:hover {
    background: #00d9ff;
    color: black;
}

footer {
    text-align: center;
    padding: 30px;
    color: #00d9ff;
    line-height: 2;
    border-top: 1px solid #00d9ff;
}

@media (max-width: 600px) {
    nav {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        margin: 5px;
    }

    header h1 {
        font-size: 35px;
    }
}
</style>
</head>

<body>

<nav>
    <h2>EKREM<span>.</span></h2>
    <div>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#contact">Contact</a>
    </div>
</nav>

<header id="home">
    <p class="welcome">WELCOME TO MY WORLD</p>
    <h1>HELLO, I'M <span>EKREM</span></h1>
    <h2>Future Developer | Gələcəyin proqramçısı</h2>
    <p>Building my future with code.</p>
    <p>Kodlarla öz gələcəyimi qururam.</p>
    <a class="btn" href="#about">DISCOVER MORE</a>
</header>

<section id="about">
    <h2>ABOUT ME | HAQQIMDA</h2>
    <p>Hello! My name is Ekrem. I am from Azerbaijan.</p>
    <p>Salam! Mənim adım Əkrəmdir. Azərbaycandanam.</p>
    <p>I love programming, technology and creating websites.</p>
    <p>Proqramlaşdırmanı və texnologiyanı sevirəm.</p>
    <h3>🌍 Country: Azerbaijan 🇦🇿</h3>
    <h3>💻 Role: Beginner Developer</h3>
</section>

<section id="skills">
    <h2>MY SKILLS | BACARIQLARIM</h2>
    <div class="skills">
        <div>HTML</div>
        <div>CSS</div>
        <div>Python</div>
        <div>GitHub</div>
    </div>
</section>

<section id="contact">
    <h2>CONTACT | ƏLAQƏ</h2>
    <p>Let's create something amazing!</p>
    <p>Gəlin möhtəşəm layihələr yaradaq!</p>
    <a class="btn" href="https://github.com/">MY GITHUB</a>
</section>

<footer>
    <p>© 2026 EKREM | ALL RIGHTS RESERVED</p>
    <p>CODE IS MY POWER ⚡</p>
</footer>

</body>
</html>
