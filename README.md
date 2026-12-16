
<!DOCTYPE html>
<html lang="az">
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
    background: #030608;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

body::before {
    content: "";
    position: fixed;
    width: 100%;
    height: 100%;
    background: radial-gradient(circle, #003b4d 0%, transparent 65%);
    opacity: 0.25;
    z-index: -1;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 25px 8%;
    background: #05090c;
    border-bottom: 1px solid #00d9ff;
    box-shadow: 0 0 20px #00d9ff44;
}

nav h2 {
    color: #00d9ff;
    text-shadow: 0 0 15px #00d9ff;
    letter-spacing: 3px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
    transition: 0.3s;
}

nav a:hover {
    color: #00d9ff;
    text-shadow: 0 0 15px #00d9ff;
}

header {
    min-height: 85vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    padding: 30px;
}

header h1 {
    font-size: 75px;
    color: #00d9ff;
    text-shadow: 0 0 10px #00d9ff, 0 0 35px #00d9ff;
    letter-spacing: 8px;
}

header p {
    margin-top: 20px;
    color: #aaa;
    font-size: 18px;
}

.terminal {
    color: #00ff9d;
    margin-top: 30px;
    border: 1px solid #00d9ff;
    padding: 20px;
    box-shadow: 0 0 20px #00d9ff55;
    background: #050a0d;
}

section {
    padding: 80px 10%;
    text-align: center;
}

section h2 {
    color: #00d9ff;
    font-size: 32px;
    margin-bottom: 35px;
    text-shadow: 0 0 15px #00d9ff;
}

.card {
    display: inline-block;
    background: #071116;
    border: 1px solid #00d9ff;
    padding: 30px;
    margin: 12px;
    min-width: 220px;
    box-shadow: 0 0 12px #00d9ff33;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 0 25px #00d9ff;
}

.card h3 {
    color: #00d9ff;
    margin-bottom: 15px;
}

.card p {
    color: #bbb;
    line-height: 1.8;
}

footer {
    text-align: center;
    padding: 35px;
    color: #00d9ff;
    border-top: 1px solid #00d9ff;
}

@media(max-width: 600px) {
    nav {
        flex-direction: column;
        gap: 20px;
    }

    nav a {
        display: inline-block;
        margin: 5px;
    }

    header h1 {
        font-size: 42px;
    }
}
</style>
</head>

<body>

<nav>
    <h2>EKREM_</h2>
    <div>
        <a href="#home">Ana səhifə</a>
        <a href="#about">Haqqımda</a>
        <a href="#roblox">Roblox</a>
        <a href="#contact">Əlaqə</a>
    </div>
</nav>

<header id="home">
    <h1>EKREM</h1>
    <p>Şəxsi Portfolio Saytı</p>

    <div class="terminal">
        > Sistem başladı...<br>
        > İstifadəçi: EKREM<br>
        > Status: ONLINE_
    </div>
</header>

<section id="about">
    <h2>HAQQIMDA</h2>

    <div class="card">
        <h3>Ad və soyad</h3>
        <p>BURADA ÖZÜN YAZ</p>
    </div>

    <div class="card">
        <h3>Ölkə</h3>
        <p>Azərbaycan 🇦🇿</p>
    </div>

    <div class="card">
        <h3>Haqqımda</h3>
        <p>BURADA ÖZÜN HAQQINDA YAZ</p>
    </div>
</section>

<section id="roblox">
    <h2>ROBLOX PROFİLİM</h2>

    <div class="card">
        <h3>Roblox istifadəçi adı</h3>
        <p>BURADA ROBLOX ADINI YAZ</p>
    </div>
</section>

<section id="contact">
    <h2>ƏLAQƏ</h2>

    <div class="card">
        <h3>GitHub</h3>
        <p>BURADA GITHUB LİNKİNİ YAZ</p>
    </div>
</section>

<footer>
    EKREM © 2026
    <p>Kodlar mənim gücümdür ⚡</p>
</footer>

</body>
</html>

