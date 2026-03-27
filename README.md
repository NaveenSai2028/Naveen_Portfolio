<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>M Naveen Sai | AI&DS Portfolio</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css"/>
    <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">

    <style>
        :root {
            --bg-dark: #050505;
            --card-bg: #0f172a;
            --accent-cyan: #22d3ee;
            --accent-purple: #818cf8;
            --text-main: #f8fafc;
            --text-dim: #94a3b8;
        }

        * {
            margin: 0; padding: 0; box-sizing: border-box;
            font-family: 'Plus Jakarta Sans', sans-serif;
            scroll-behavior: smooth;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            overflow-x: hidden;
        }

        /* --- Custom Scrollbar --- */
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: #050505; }
        ::-webkit-scrollbar-thumb { background: #1e293b; border-radius: 10px; }
        ::-webkit-scrollbar-thumb:hover { background: var(--accent-cyan); }

        /* --- Hero Section --- */
        header {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            background: radial-gradient(circle at center, #1e293b 0%, #050505 100%);
            position: relative;
            text-align: center;
            padding: 20px;
        }

        .profile-container {
            position: relative;
            margin-bottom: 30px;
        }

        header img.profile {
            width: 180px;
            height: 180px;
            border-radius: 50%;
            border: 3px solid var(--accent-cyan);
            padding: 5px;
            box-shadow: 0 0 30px rgba(34, 211, 238, 0.3);
            object-fit: cover;
        }

        header h1 {
            font-size: 4rem;
            font-weight: 800;
            background: linear-gradient(to right, #fff, var(--accent-cyan));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 10px;
        }

        .typewriter {
            font-size: 1.2rem;
            color: var(--accent-cyan);
            font-family: monospace;
            border-right: 2px solid;
            width: fit-content;
            margin: 0 auto;
            white-space: nowrap;
            overflow: hidden;
            animation: typing 3.5s steps(40, end), blink .75s step-end infinite;
        }

        /* --- Navigation --- */
        nav {
            position: sticky;
            top: 0;
            background: rgba(5, 5, 5, 0.8);
            backdrop-filter: blur(15px);
            padding: 20px 0;
            z-index: 1000;
            border-bottom: 1px solid #1e293b;
        }

        nav .container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 0 20px;
        }

        nav a {
            color: var(--text-dim);
            text-decoration: none;
            margin-left: 25px;
            font-weight: 600;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        nav a:hover { color: var(--accent-cyan); }

        /* --- Sections --- */
        section {
            max-width: 1100px;
            margin: 100px auto;
            padding: 0 20px;
        }

        .section-title {
            font-size: 2.5rem;
            margin-bottom: 50px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .section-title::after {
            content: "";
            height: 2px;
            flex-grow: 1;
            background: linear-gradient(to right, var(--accent-cyan), transparent);
        }

        /* --- Skill Pills --- */
        .skills-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
        }

        .skill-tag {
            background: #1e293b;
            padding: 12px 25px;
            border-radius: 12px;
            border: 1px solid #334155;
            display: flex;
            align-items: center;
            gap: 10px;
            transition: 0.3s;
        }

        .skill-tag:hover {
            border-color: var(--accent-cyan);
            transform: translateY(-5px);
            background: rgba(34, 211, 238, 0.1);
        }

        /* --- Project Cards --- */
        .project-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid #1e293b;
            border-radius: 20px;
            padding: 30px;
            transition: 0.4s;
            position: relative;
            overflow: hidden;
        }

        .card:hover {
            border-color: var(--accent-purple);
            box-shadow: 0 10px 30px rgba(129, 140, 248, 0.1);
        }

        .card h3 { color: var(--accent-cyan); margin-bottom: 15px; }

        /* --- Education Timeline --- */
        .edu-item {
            border-left: 2px solid var(--accent-cyan);
            padding-left: 30px;
            position: relative;
            margin-bottom: 40px;
        }

        .edu-item::before {
            content: "";
            width: 15px;
            height: 15px;
            background: var(--accent-cyan);
            position: absolute;
            left: -9px;
            top: 5px;
            border-radius: 50%;
        }

        /* --- Footer/Contact --- */
        footer {
            background: #0a0a0a;
            padding: 80px 20px;
            text-align: center;
            border-top: 1px solid #1e293b;
        }

        .btn-contact {
            padding: 15px 40px;
            background: var(--accent-cyan);
            color: #000;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 700;
            display: inline-block;
            margin-top: 20px;
        }

        @keyframes typing { from { width: 0 } to { width: 100% } }
        @keyframes blink { from, to { border-color: transparent } 50% { border-color: var(--accent-cyan) } }

        @media (max-width: 768px) {
            header h1 { font-size: 2.5rem; }
            nav .container { justify-content: center; }
            nav a { margin: 0 10px; font-size: 0.8rem; }
        }
    </style>
</head>
<body>

    <header>
        <div class="profile-container" data-aos="zoom-in">
            <img class="profile" src="https://i.pinimg.com/736x/5d/40/52/5d4052ddc3545176db7564932269a0db.jpg" alt="M Naveen Sai">
        </div>
        <h1 data-aos="fade-up">M Naveen Sai</h1>
        <div class="typewriter">B.Tech Student — Artificial Intelligence & Data Science</div>
    </header>

    <nav>
        <div class="container">
            <div style="font-weight: 800; color: var(--accent-cyan);"></div>
            <div>
                <a href="#about">About</a>
                <a href="#skills">Skills</a>
                <a href="#projects">Projects</a>
                <a href="#certificates">Achievements</a>
                <a href="#contact">Contact</a>
            </div>
        </div>
    </nav>

    <section id="about" data-aos="fade-up">
        <h2 class="section-title">About Me</h2>
        <p style="font-size: 1.2rem; color: var(--text-dim); line-height: 1.8;">
            Hello! I am <span style="color: var(--accent-cyan);">M Naveen Sai</span>, a 2nd-year B.Tech student specializing in Artificial Intelligence & Data Science. 
            I bridge the gap between complex data and elegant user interfaces. I’m passionate about building 
            scalable web solutions and exploring the future of Machine Learning.
        </p>
    </section>

    <section id="education">
        <h2 class="section-title" data-aos="fade-right">Education</h2>
        <div class="edu-item" data-aos="fade-up">
            <h3>B.Tech (AI & DS)</h3>
            <p style="color: var(--accent-cyan);">Mother Theresa Institute of Engineering and Technology</p>
            <p>2024–2028 | <b>CGPA: 8.5</b></p>
        </div>
        <div class="edu-item" data-aos="fade-up" data-aos-delay="100">
            <h3>Intermediate (+2)</h3>
            <p style="color: var(--accent-cyan);">Mother Theresa Junior College</p>
            <p> 2022–2024 — <b>91%</b></p>
        </div>
        <div class="edu-item" data-aos="fade-up" data-aos-delay="200">
            <h3>SSC (10th Grade)</h3>
            <p style="color: var(--accent-cyan);">Sri Sarada English Medium High School </p>
            <p> 2022 — <b>89%</b></p>
        </div>
    </section>

    <section id="skills">
        <h2 class="section-title" data-aos="fade-right">Tech Stack</h2>
        <div class="skills-grid">
                       
            <div class="skill-tag" data-aos="zoom-in" data-aos-delay="300"><i class="fab fa-html5" style="color: #e34c26;"></i> HTML/CSS</div>
                        <div class="skill-tag" data-aos="zoom-in" data-aos-delay="200"><i class="fas fa-code" style="color: #a8b9cc;"></i> C Language</div>
                        <div class="skill-tag" data-aos="zoom-in" data-aos-delay="400"><i class="fab fa-js" style="color: #f7df1e;"></i> JavaScript</div>

            <div class="skill-tag" data-aos="zoom-in"><i class="fab fa-python" style="color: #3776ab;"></i> Python</div>
            <div class="skill-tag" data-aos="zoom-in" data-aos-delay="100"><i class="fab fa-java" style="color: #f89820;"></i> Java</div>
            <div class="skill-tag" data-aos="zoom-in" data-aos-delay="500"><i class="fab fa-php" style="color: #777bb4;"></i> PHP</div>
        </div>
    </section>

    <section id="projects">
        <h2 class="section-title" data-aos="fade-right">Projects</h2>
        <div class="project-grid">
            <div class="card" data-aos="fade-up">
                <h3>01. College Result Portal</h3>
                <p style="color: var(--text-dim);">A dynamic student portal using JavaScript . Features secure login and real-time result viewing.</p>
                  <a href="https://script.google.com/macros/s/AKfycbxJtGzcKf18-ol6cb4ZiiN2cSxJNcN0vQQPVDe8T8FIgj0dFOxI2uqQAAq5AmO6Zw45Yw/exec" target="_blank" class="btn-contact">View the Portal</a>
            </div>
            <div class="card" data-aos="fade-up" data-aos-delay="100">
                <h3>02. Canteen Management</h3>
                <p style="color: var(--text-dim);">Full-stack web application for automating order tracking and inventory within a college canteen environment using PHP and SQL database.</p>
                  <a href="https://youtu.be/fxZd3JlfTio?si=JPWO6Axy1AuLPeKK"  target="_blank" class="btn-contact">View the Project</a>
            </div>
            <div class="card" data-aos="fade-up" data-aos-delay="300">
                <h3>03. EEG Analysis Project</h3>
                <p style="color: var(--text-dim);">A linear logical tool designed with Python to Analysis of Depression Detector of Patients.</p>
                  <a href="https://youtu.be/15k027vWLOc?si=lV4VSR-VjYh6NaEx" target="_blank" class="btn-contact">View the Project</a>
            </div>
            <div class="card" data-aos="fade-up" data-aos-delay="200">
                <h3>04. Personal Portfolio</h3>
                <p style="color: var(--text-dim);">A responsive personal brand showcase using modern CSS and AOS animation libraries.</p>
            </div>
            <div class="card" data-aos="fade-up" data-aos-delay="300">
                <h3>05. Java Calculator</h3>
                <p style="color: var(--text-dim);">A logical tool designed for complex mathematical operations using Java backend logic.</p>
            </div>
        </div>
    </section>

    <section id="certificates">
        <h2 class="section-title" data-aos="fade-right">Achievements</h2>
        <ul style="list-style: none; color: var(--text-dim);">
            <li style="margin-bottom: 15px;"><i class="fas fa-trophy" style="color: gold; margin-right: 10px;"></i> 1st Prize — ProjectExpo Winner, Kuppam Engineering College</li>
            <li style="margin-bottom: 15px;"><i class="fas fa-laptop-code" style="color: var(--accent-cyan); margin-right: 10px;"></i> 24 Hour Hackathon Winner — M.T.I.E.T</li>
            <li style="margin-bottom: 15px;"><i class="fas fa-certificate" style="color: var(--accent-purple); margin-right: 10px;"></i> Virtual Internship — Cloud Gen AI</li>
            <li style="margin-bottom: 15px;"><i class="fas fa-check-circle" style="color: #22c55e; margin-right: 10px;"></i> IIITK Hands-on Project Completion</li>
        </ul>
    </section>

    <footer id="contact">
        <h2 style="font-size: 2.5rem; margin-bottom: 20px;">Ready to work together?</h2>
        <p style="color: var(--text-dim);">I am currently looking for AI & Web Development Internships.</p>
        <a href="mailto:naveenmuthu2028@gmail.com" class="btn-contact">Email Me Now</a>
        <div style="margin-top: 40px;">
            <a href="tel:+919505482090" style="color: white; margin: 0 20px; text-decoration: none;"><i class="fas fa-phone"></i> +91 95054 82092</a>
        </div>
        <p style="margin-top: 60px; color: #444; font-size: 0.8rem;">© 2026 M Naveen Sai | Designed for AI Future</p>
    </footer>

    <script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
    <script>
        AOS.init({
            duration: 800,
            once: true,
        });
    </script>
</body>
</html>
