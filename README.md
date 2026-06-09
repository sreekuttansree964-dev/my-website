<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Delta Shine Glass & Aluminium</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    line-height:1.6;
}

header{
    background:#003E8A;
    color:white;
    padding:15px 50px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

nav a{
    color:white;
    text-decoration:none;
    margin-left:20px;
}

.hero{
    background:linear-gradient(rgba(0,0,0,.5),rgba(0,0,0,.5)),
    url('hero-image.jpg');
    background-size:cover;
    background-position:center;
    height:500px;
    color:white;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
}

.hero h1{
    font-size:48px;
    margin-bottom:15px;
}

.btn{
    display:inline-block;
    background:#0A84FF;
    color:white;
    padding:12px 25px;
    text-decoration:none;
    border-radius:5px;
    margin-top:20px;
}

section{
    padding:70px 10%;
}

.services{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#f4f4f4;
    padding:25px;
    border-radius:10px;
}

.projects{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:20px;
}

.project{
    background:#eee;
    height:220px;
    border-radius:10px;
}

.contact{
    background:#003E8A;
    color:white;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:20px;
}
</style>
</head>

<body>

<header>
    <h2>DELTA SHINE</h2>

    <nav>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

<section class="hero">
    <div>
        <h1>DELTA SHINE GLASS & ALUMINIUM</h1>

        <p>Premium Glass, Aluminium & Architectural Solutions Across UAE</p>

        <a href="#contact" class="btn">Request a Quote</a>
    </div>
</section>

<section id="about">
    <h2>About Us</h2>
    <br>
    <p>
        Delta Shine Glass & Aluminium specializes in aluminium fabrication,
        curtain wall systems, glass partitions, railings, ACP cladding,
        skylights, canopies and maintenance solutions throughout the UAE.
    </p>
</section>

<section id="services">
    <h2>Our Services</h2>
    <br>

    <div class="services">

        <div class="card">
            <h3>Aluminium Doors & Windows</h3>
        </div>

        <div class="card">
            <h3>Curtain Wall Systems</h3>
        </div>

        <div class="card">
            <h3>Glass Partitions</h3>
        </div>

        <div class="card">
            <h3>Glass Railings</h3>
        </div>

        <div class="card">
            <h3>ACP Cladding</h3>
        </div>

        <div class="card">
            <h3>Maintenance Services</h3>
        </div>

    </div>
</section>

<section id="projects">
    <h2>Recent Projects</h2>
    <br>

    <div class="projects">

        <div class="project"></div>
        <div class="project"></div>
        <div class="project"></div>

    </div>

</section>

<section class="contact" id="contact">

    <h2>Contact Us</h2>

    <br>

    <p><strong>Phone:</strong> +971 52 175 3821</p>
    <p><strong>WhatsApp:</strong> +971 52 581 9016</p>
    <p><strong>Email:</strong> info@deltashine.ae</p>
    <p><strong>Location:</strong> United Arab Emirates</p>

</section>

<footer>

    <p>
        © 2026 Delta Shine Glass & Aluminium.
        All Rights Reserved.
    </p>

</footer>

</body>
</html>
