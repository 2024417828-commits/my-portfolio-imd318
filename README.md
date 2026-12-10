[PORTFOLIO IMD 318 FINAL.html](https://github.com/user-attachments/files/36180911/PORTFOLIO.IMD.318.FINAL.html)

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Muhammad Adif Haqim - Personal Portfolio">
<title>Muhammad Adif Haqim | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700;800&family=Oswald:wght@500;600;700&display=swap" rel="stylesheet">

<style>

/* ==============================
   GENERAL SETTINGS
============================== */

:root {
    --cream: #f3dba3;
    --light-cream: #f9e9c4;
    --blue: #5d6d9b;
    --dark-blue: #465780;
    --white: #fff9eb;
    --ink: #354568;
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: 'DM Sans', sans-serif;
    background: #87906a;
    color: var(--ink);
}

a {
    text-decoration: none;
    color: inherit;
}

img {
    max-width: 100%;
    display: block;
}

.container {
    width: 100%;
    max-width: 1150px;
    margin: auto;
    overflow: hidden;
    background: var(--cream);
}

/* ==============================
   NAVIGATION
============================== */

header {
    min-height: 570px;
    background: var(--cream);
    position: relative;
    padding: 25px 5%;
    overflow: hidden;
}

nav {
    display: flex;
    justify-content: center;
    gap: 65px;
    position: relative;
    z-index: 5;
}

nav a {
    font-size: 14px;
    font-weight: 800;
    text-transform: uppercase;
    transition: .3s;
}

nav a:hover {
    color: #b18a3c;
}

.hero-small {
    position: absolute;
    top: 25%;
    left: 5%;
    font-family: 'Oswald', sans-serif;
    font-size: 45px;
    color: var(--blue);
    z-index: 2;
}

.hero-title {
    position: absolute;
    top: 32%;
    left: 4%;
    font-family: 'Oswald', sans-serif;
    font-size: clamp(75px, 16vw, 180px);
    font-weight: 700;
    letter-spacing: -8px;
    color: var(--blue);
    line-height: 1;
    z-index: 1;
    white-space: nowrap;
}

.hero-image {
    position: absolute;
    width: 40%;
    height: 75%;
    right: 27%;
    bottom: 0;
    object-fit: cover;
    object-position: center top;
    mix-blend-mode: multiply;
    -webkit-mask-image: linear-gradient(to bottom, black 85%, transparent);
    mask-image: linear-gradient(to bottom, black 85%, transparent);
    z-index: 3;
}

.hero-description {
    position: absolute;
    bottom: 12%;
    left: 5%;
    max-width: 320px;
    font-size: 14px;
    font-weight: 700;
    line-height: 1.6;
    z-index: 4;
}

.hero-social {
    position: absolute;
    right: 6%;
    bottom: 12%;
    display: flex;
    gap: 20px;
    z-index: 4;
}

.hero-social a {
    font-size: 25px;
    font-weight: 800;
    color: var(--blue);
}

/* ==============================
   SECTION GENERAL
============================== */

section {
    padding: 75px 5%;
}

.section-label {
    font-size: 12px;
    font-weight: 800;
    letter-spacing: 3px;
    margin-bottom: 12px;
}

.section-title {
    font-family: 'Oswald', sans-serif;
    font-size: clamp(55px, 8vw, 100px);
    line-height: 1;
    text-align: center;
    color: var(--blue);
    text-transform: uppercase;
    margin-bottom: 35px;
}

.section-intro {
    max-width: 650px;
    margin: -15px auto 40px;
    text-align: center;
    font-weight: 600;
    line-height: 1.7;
}

/* ==============================
   ABOUT ME
============================== */

.about {
    background: var(--blue);
    color: var(--white);
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    gap: 40px;
}

.about h2 {
    font-family: 'Oswald', sans-serif;
    font-size: clamp(55px, 7vw, 85px);
    color: var(--cream);
    margin-bottom: 20px;
}

.about p {
    font-size: 15px;
    line-height: 1.8;
    font-weight: 600;
    margin-bottom: 18px;
}

.about-image {
    height: 440px;
    border: 3px solid var(--cream);
    border-radius: 7px;
    overflow: hidden;
}

.about-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 10px;
    margin: 30px 0;
    text-align: center;
}

.stats h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 28px;
    color: var(--cream);
}

.stats span {
    font-size: 10px;
    font-weight: 800;
    text-transform: uppercase;
}

.interests {
    background: var(--cream);
    color: var(--blue);
    padding: 17px;
    border-radius: 5px;
}

.interests h4 {
    text-align: center;
    font-size: 11px;
    margin-bottom: 10px;
}

.interest-list {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 10px;
    font-size: 12px;
    font-weight: 800;
}

/* ==============================
   BIODATA
============================== */

.biodata {
    background: var(--light-cream);
}

.biodata-container {
    max-width: 900px;
    margin: auto;
    background: var(--blue);
    color: var(--white);
    padding: 40px;
    border-left: 9px solid var(--dark-blue);
}

.biodata-container h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 32px;
    color: var(--cream);
    margin-bottom: 25px;
}

.biodata-row {
    display: grid;
    grid-template-columns: 180px 1fr;
    gap: 15px;
    padding: 15px 0;
    border-bottom: 1px solid rgba(255,255,255,.3);
    font-size: 14px;
}

.biodata-row strong {
    color: var(--cream);
}

/* ==============================
   SKILLS
============================== */

.skills {
    background: var(--cream);
}

.skills-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
}

.skill-card {
    background: var(--blue);
    color: var(--white);
    padding: 28px;
    min-height: 190px;
    transition: .3s;
}

.skill-card:hover {
    transform: translateY(-7px);
}

.skill-card .number {
    font-family: 'Oswald', sans-serif;
    font-size: 30px;
    color: var(--cream);
}

.skill-card h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 23px;
    margin: 10px 0;
    text-transform: uppercase;
}

.skill-card p {
    font-size: 13px;
    line-height: 1.7;
}

/* ==============================
   EDUCATION
============================== */

.education {
    background: var(--light-cream);
}

.education-card {
    max-width: 800px;
    margin: auto;
    padding: 35px;
    background: var(--blue);
    color: var(--white);
    border-left: 9px solid var(--dark-blue);
}

.education-card .year {
    color: var(--cream);
    font-weight: 800;
    font-size: 13px;
    letter-spacing: 2px;
}

.education-card h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 35px;
    margin: 12px 0;
    text-transform: uppercase;
}

.education-card h4 {
    color: var(--cream);
    margin-bottom: 12px;
}

.education-card p {
    font-size: 14px;
    line-height: 1.8;
}

/* ==============================
   EXPERIENCE
============================== */

.experience {
    background: var(--blue);
    color: var(--white);
}

.experience .section-title {
    color: var(--cream);
}

.experience .section-label {
    color: var(--cream);
    text-align: center;
}

.experience .section-intro {
    color: var(--white);
}

.experience-content {
    display: grid;
    grid-template-columns: 0.7fr 1.3fr;
    gap: 40px;
}

.experience-year {
    border: 1px solid rgba(255,255,255,.4);
    padding: 25px;
}

.experience-year h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 35px;
    color: var(--cream);
}

.experience-details {
    border-left: 2px solid var(--cream);
    padding-left: 30px;
    position: relative;
}

.experience-details::before {
    content: "";
    position: absolute;
    left: -8px;
    top: 5px;
    width: 14px;
    height: 14px;
    background: var(--cream);
    border-radius: 50%;
}

.experience-details .date {
    color: var(--cream);
    font-weight: 800;
    font-size: 13px;
}

.experience-details h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 30px;
    margin: 12px 0;
}

.experience-details p,
.experience-details li {
    font-size: 14px;
    line-height: 1.8;
}

.experience-details ul {
    margin: 15px 0 30px 20px;
}

/* ==============================
   ACTIVITIES
============================== */

.activities {
    background: var(--cream);
}

.activities-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 18px;
}

.activity-card {
    background: var(--blue);
    color: var(--white);
    overflow: hidden;
}

.activity-card img {
    width: 100%;
    height: 230px;
    object-fit: cover;
    transition: .4s;
}

.activity-card:hover img {
    transform: scale(1.05);
}

.activity-text {
    padding: 22px;
}

.activity-text span {
    color: var(--cream);
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 2px;
}

.activity-text h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 23px;
    margin: 10px 0;
    text-transform: uppercase;
}

.activity-text p {
    font-size: 13px;
    line-height: 1.7;
}

/* ==============================
   CONTACT
============================== */

.contact {
    background: var(--blue);
    color: var(--white);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 45px;
    align-items: center;
}

.contact h2 {
    font-family: 'Oswald', sans-serif;
    font-size: clamp(45px, 6vw, 75px);
    color: var(--cream);
    line-height: 1.05;
    margin-bottom: 20px;
}

.contact p {
    font-size: 14px;
    line-height: 1.8;
}

.contact-button {
    display: inline-block;
    margin-top: 25px;
    background: var(--cream);
    color: var(--blue);
    padding: 14px 25px;
    font-weight: 800;
    transition: .3s;
}

.contact-button:hover {
    background: white;
    transform: translateY(-4px);
}

.contact-info {
    border: 1px solid rgba(255,255,255,.4);
    padding: 30px;
}

.contact-info h3 {
    font-family: 'Oswald', sans-serif;
    font-size: 28px;
    color: var(--cream);
    margin-bottom: 20px;
}

.contact-info div {
    margin-bottom: 18px;
    overflow-wrap: anywhere;
}

.contact-info span {
    display: block;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 2px;
    color: var(--cream);
    margin-bottom: 5px;
}

/* ==============================
   FOOTER
============================== */

footer {
    background: var(--dark-blue);
    color: var(--white);
    padding: 25px 5%;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 15px;
    font-size: 12px;
}

footer strong {
    color: var(--cream);
}

footer a:hover {
    color: var(--cream);
}

/* ==============================
   RESPONSIVE DESIGN
============================== */

@media (max-width: 768px) {

    header {
        min-height: 480px;
    }

    nav {
        gap: 18px;
    }

    nav a {
        font-size: 10px;
    }

    .hero-title {
        font-size: 16vw;
        letter-spacing: -4px;
    }

    .hero-image {
        width: 55%;
        right: 20%;
        height: 65%;
    }

    .hero-description {
        max-width: 200px;
        font-size: 11px;
    }

    .about,
    .contact {
        grid-template-columns: 1fr;
    }

    .about-image {
        height: 350px;
    }

    .biodata-container {
        padding: 25px;
    }

    .biodata-row {
        grid-template-columns: 130px 1fr;
    }

    .skills-grid,
    .activities-grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .experience-content {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 480px) {

    header {
        min-height: 430px;
    }

    nav {
        gap: 12px;
    }

    nav a {
        font-size: 9px;
    }

    .hero-small {
        font-size: 30px;
    }

    .hero-title {
        top: 35%;
        font-size: 15vw;
    }

    .hero-image {
        width: 65%;
        right: 15%;
        height: 60%;
    }

    .hero-description {
        max-width: 160px;
        font-size: 9px;
        bottom: 7%;
    }

    .hero-social {
        bottom: 7%;
        gap: 10px;
    }

    .hero-social a {
        font-size: 18px;
    }

    section {
        padding: 55px 6%;
    }

    .skills-grid,
    .activities-grid {
        grid-template-columns: 1fr;
    }

    .section-title {
        font-size: 55px;
    }

    .about-image {
        height: 280px;
    }

    .stats h3 {
        font-size: 21px;
    }

    .stats span {
        font-size: 8px;
    }

    footer {
        justify-content: center;
        text-align: center;
    }
}

</style>
</head>

<body>

<div class="container">

<!-- ==============================
     HERO SECTION
============================== -->

<header id="home">

    <nav>
        <a href="#about">About Me</a>
        <a href="#biodata">Biodata</a>
        <a href="#education">Education</a>
        <a href="#experience">Experience</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="hero-small">MY</div>

    <h1 class="hero-title">PORTFOLIO</h1>

    <!-- Replace with your own photograph -->
    <img src="images/profile.jpg" class="hero-image" alt="Muhammad Adif Haqim">

    <p class="hero-description">
        Creating meaningful experiences through information,
        technology and continuous learning.
    </p>

    <div class="hero-social">
        <a href="mailto:adifhaqim.ramli06@gmail.com">✉</a>
        <a href="https://www.linkedin.com/" target="_blank" rel="noopener">in</a>
        <a href="#contact">↗</a>
    </div>

</header>


<!-- ==============================
     ABOUT ME
============================== -->

<section class="about" id="about">

    <div>

        <div class="section-label">GET TO KNOW ME</div>

        <h2>Hi, I'm Adif</h2>

        <p>
            My name is Muhammad Adif Haqim. I am a Diploma
            in Information Management student at Universiti
            Teknologi MARA (UiTM).
        </p>

        <p>
            I have an interest in records management,
            information organisation and information technology.
            I enjoy learning new things, gaining practical
            experience and working with others.
        </p>

        <div class="stats">

            <div>
                <h3>UiTM</h3>
                <span>University</span>
            </div>

            <div>
                <h3>8 Weeks</h3>
                <span>Internship</span>
            </div>

            <div>
                <h3>2026</h3>
                <span>Experience</span>
            </div>

        </div>

        <div class="interests">

            <h4>MY AREAS OF INTEREST</h4>

            <div class="interest-list">
                <span>Records</span>
                <span>Information</span>
                <span>Technology</span>
                <span>Administration</span>
            </div>

        </div>

    </div>

    <div class="about-image">
        <img src="images/profile.jpg" alt="Adif's profile photograph">
    </div>

</section>


<!-- ==============================
     BIODATA
============================== -->

<section class="biodata" id="biodata">

    <div class="section-label" style="text-align:center;">
        PERSONAL INFORMATION
    </div>

    <h2 class="section-title">My Biodata</h2>

    <p class="section-intro">
        Get to know more about me through my personal information.
    </p>

    <div class="biodata-container">

        <h3>Personal Details</h3>

        <div class="biodata-row">
            <strong>Full Name</strong>
            <span>Muhammad Adif Haqim Bin Ramli</span>
        </div>

        <div class="biodata-row">
            <strong>Student ID</strong>
            <span>2024417828</span>
        </div>

        <div class="biodata-row">
            <strong>Date of Birth</strong>
            <span>14/12/2006</span>
        </div>

        <div class="biodata-row">
            <strong>Gender</strong>
            <span>Male</span>
        </div>

        <div class="biodata-row">
            <strong>Nationality</strong>
            <span>Malaysian</span>
        </div>

        <div class="biodata-row">
            <strong>Programme</strong>
            <span>Diploma in Information Management</span>
        </div>

        <div class="biodata-row">
            <strong>University</strong>
            <span>Universiti Teknologi MARA (UiTM)</span>
        </div>

        <div class="biodata-row">
            <strong>Campus</strong>
            <span>Johor, Segamat Campus</span>
        </div>

        <div class="biodata-row">
            <strong>Location</strong>
            <span>Johor, Malaysia</span>
        </div>

    </div>

</section>


<!-- ==============================
     SKILLS
============================== -->

<section class="skills" id="skills">

    <div class="section-label" style="text-align:center;">
        WHAT I CAN DO
    </div>

    <h2 class="section-title">My Skills</h2>

    <p class="section-intro">
        Skills and knowledge developed through academic
        learning, assignments and industrial training.
    </p>

    <div class="skills-grid">

        <div class="skill-card">
            <span class="number">01 /</span>
            <h3>Records Management</h3>
            <p>
                Basic knowledge of filing systems,
                document handling and records organisation.
            </p>
        </div>

        <div class="skill-card">
            <span class="number">02 /</span>
            <h3>Microsoft Office</h3>
            <p>
                Using Microsoft Word, Excel and PowerPoint
                for documents, data and presentations.
            </p>
        </div>

        <div class="skill-card">
            <span class="number">03 /</span>
            <h3>Digital Creativity</h3>
            <p>
                Preparing certificates, posters and
                visual materials using Canva.
            </p>
        </div>

        <div class="skill-card">
            <span class="number">04 /</span>
            <h3>Administration</h3>
            <p>
                Document preparation, office filing,
                data entry and administrative support.
            </p>
        </div>

        <div class="skill-card">
            <span class="number">05 /</span>
            <h3>Communication</h3>
            <p>
                Communicating with staff and visitors
                and assisting with customer service.
            </p>
        </div>

        <div class="skill-card">
            <span class="number">06 /</span>
            <h3>Teamwork</h3>
            <p>
                Working with others during meetings,
                programmes and departmental activities.
            </p>
        </div>

    </div>

</section>


<!-- ==============================
     EDUCATION
============================== -->

<section class="education" id="education">

    <div class="section-label" style="text-align:center;">
        MY ACADEMIC BACKGROUND
    </div>

    <h2 class="section-title">Education</h2>

    <div class="education-card">

        <span class="year">DIPLOMA PROGRAMME</span>

        <h3>Universiti Teknologi MARA</h3>

        <h4>Diploma in Information Management</h4>

        <p>
            Universiti Teknologi MARA (UiTM),
            Cawangan Johor, Kampus Segamat.
        </p>

        <p>
            Academic subjects include records management,
            information organisation, documentation,
            metadata and information systems.
        </p>

    </div>

</section>


<!-- ==============================
     WORK EXPERIENCE
============================== -->

<section class="experience" id="experience">

    <div class="section-label">LEARNING THROUGH EXPERIENCE</div>

    <h2 class="section-title">Work Experience</h2>

    <p class="section-intro">
        Practical exposure to office administration
        and education-sector operations.
    </p>

    <div class="experience-content">

        <div class="experience-year">
            <h3>2026</h3>
            <h4>Industrial Training</h4>
            <p>
                Eight-week industrial training in an
                education administration environment.
            </p>
        </div>

        <div class="experience-details">

            <span class="date">
                27 JULY – 18 SEPTEMBER 2026
            </span>

            <h3>Pejabat Pendidikan Daerah Kota Tinggi</h3>

            <p>
                <strong>Department:</strong>
                Sektor Pembangunan Murid
            </p>

            <p>
                Completed an eight-week industrial training
                programme and gained practical experience
                in records handling, office administration
                and programme support.
            </p>

            <ul>
                <li>Managed incoming and outgoing letters according to assigned files.</li>
                <li>Stamped, arranged and filed official documents.</li>
                <li>Assisted with front desk and customer service tasks.</li>
                <li>Performed data entry and organised financial documents.</li>
                <li>Prepared certificates using Canva, Word and Excel.</li>
                <li>Assisted with meetings and departmental programmes.</li>
                <li>Participated in school activities and event preparation.</li>
            </ul>

        </div>

    </div>

</section>


<!-- ==============================
     ACTIVITIES
============================== -->

<section class="activities" id="activities">

    <div class="section-label" style="text-align:center;">
        PRACTICAL LEARNING
    </div>

    <h2 class="section-title">Activities & Work</h2>

    <p class="section-intro">
        Selected tasks and activities during my
        industrial training at PPD Kota Tinggi.
    </p>

    <div class="activities-grid">

        <div class="activity-card">

            <img
                src="images/xtvt1.jpg"
                alt="Administrative and Customer Service Assistant">

            <div class="activity-text">
                <span>Administrative and Customer Service Assistan</span>
                <h3>Admin & Customer Service Assistant</h3>
                <p>
                    Providing Customer Service by assisting visitors and directing them to 
                    the appropriate departments
                    
                </p>
            </div>
        </div>

        <div class="activity-card">

            <img
                src="images/xtvt2.jpg"
                alt="Event and programme">

            <div class="activity-text">
                <span>PROGRAMME SUPPORT</span>
                <h3>Events & Activities</h3>
                <p>
                    Supporting programme preparation,
                    registration and departmental events.
                </p>
            </div>

        </div>

        <div class="activity-card">

            <img
                src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?w=800"
                alt="Digital work">

            <div class="activity-text">
                <span>DIGITAL SKILLS</span>
                <h3>Creative & Digital Materials</h3>
                <p>
                    Preparing certificates, posters
                    and visual materials using digital tools.
                </p>
            </div>

        </div>

    </div>

</section>


<!-- ==============================
     CONTACT
============================== -->

<section class="contact" id="contact">

    <div>

        <div class="section-label">GET IN TOUCH</div>

        <h2>Let's Connect<br> & Work Together.</h2>

        <p>
            Thank you for visiting my personal portfolio.
            I welcome opportunities to learn, connect
            and gain further experience.
        </p>

        <a href="mailto:adifhaqim.ramli06@gmail.com" class="contact-button">
            EMAIL ME ↗
        </a>

    </div>

    <div class="contact-info">

        <h3>Contact Information</h3>

        <div>
            <span>EMAIL</span>
            adifhaqim.ramli06@gmail.com
        </div>

        <div>
            <span>UNIVERSITY</span>
            Universiti Teknologi MARA (UiTM)
        </div>

        <div>
            <span>PROGRAMME</span>
            Diploma in Information Management
        </div>

        <div>
            <span>LOCATION</span>
            Johor, Malaysia
        </div>

    </div>

</section>


<!-- ==============================
     FOOTER
============================== -->

<footer>

    <span>
        © 2026 <strong>MUHAMMAD ADIF HAQIM</strong>
    </span>

    <span>PERSONAL PORTFOLIO WEBSITE</span>

    <a href="#home">BACK TO TOP ↑</a>

</footer>

</div>

</body>
</html>

