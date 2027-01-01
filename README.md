# vincent-restoration
[index.html](https://github.com/user-attachments/files/37067517/index.html)

[style.css](https://github.com/user-attachments/files/37067519/style.css)[style.css](https://github.com/user-attachments/files/37067520/style.css)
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
    color: #222;
    background: #fff;
}

.header {
    height: 85px;
    padding: 0 7%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: white;
}

.logo {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    letter-spacing: 2px;
    color: #171717;
    text-decoration: none;
}

.logo span {
    display: block;
    font-family: 'DM Sans', sans-serif;
    font-size: 9px;
    letter-spacing: 4px;
    margin-top: 3px;
}

nav {
    display: flex;
    align-items: center;
    gap: 35px;
}

nav a {
    color: #333;
    text-decoration: none;
    font-size: 11px;
    letter-spacing: 1.5px;
    text-transform: uppercase;
}

nav a:hover {
    color: #999;
}

.nav-button {
    border: 1px solid #222;
    padding: 13px 20px;
}

.hero {
    height: 680px;
    min-height: 550px;
    position: relative;
    display: flex;
    align-items: center;
    color: white;
    overflow: hidden;
    background: #333;
}

.hero-image {
    position: absolute;
    inset: 0;
    background-image: url("images/kitchen-green.jpg");
    background-size: cover;
    background-position: center;
}

.hero-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(90deg, rgba(0,0,0,.72), rgba(0,0,0,.12));
}

.hero-content {
    position: relative;
    z-index: 2;
    max-width: 750px;
    padding: 0 10%;
}

.eyebrow {
    font-size: 10px;
    letter-spacing: 3px;
    font-weight: 600;
    margin-bottom: 25px;
    color: #ddd;
}

.eyebrow.dark {
    color: #777;
}

.hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(48px, 6vw, 78px);
    font-weight: 400;
    line-height: 1.12;
    margin-bottom: 25px;
}

.hero-description {
    max-width: 430px;
    font-size: 15px;
    line-height: 1.9;
    color: #eee;
    margin-bottom: 35px;
}

.light-button,
.dark-button {
    display: inline-block;
    padding: 17px 25px;
    text-decoration: none;
    font-size: 10px;
    letter-spacing: 2px;
    transition: .2s;
}

.light-button {
    color: #111;
    background: white;
}

.light-button:hover {
    background: #ddd;
}

.dark-button {
    color: white;
    background: #202020;
}

.dark-button:hover {
    background: #555;
}

.hero-bottom {
    position: absolute;
    bottom: 30px;
    left: 7%;
    right: 7%;
    display: flex;
    justify-content: space-between;
    font-size: 9px;
    letter-spacing: 2px;
    z-index: 2;
}

.section-padding {
    padding: 110px 10%;
}

.intro {
    text-align: center;
    max-width: 1050px;
    margin: auto;
}

.intro h2,
.section-heading h2,
.contact h2 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(36px, 4vw, 53px);
    line-height: 1.25;
    font-weight: 400;
}

.intro > p:last-child {
    max-width: 600px;
    margin: 25px auto 0;
    line-height: 2;
    color: #777;
    font-size: 14px;
}

.services {
    background: #f5f5f3;
}

.section-heading {
    display: flex;
    justify-content: space-between;
    align-items: end;
    margin-bottom: 55px;
}

.section-heading > p {
    color: #777;
    font-size: 13px;
}

.service-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 30px;
}

.service-card {
    border-top: 1px solid #ccc;
    padding-top: 25px;
}

.service-card span {
    font-size: 11px;
    color: #999;
    letter-spacing: 2px;
}

.service-card h3 {
    font-family: 'Playfair Display', serif;
    font-size: 23px;
    font-weight: 400;
    margin: 25px 0 15px;
}

.service-card p {
    font-size: 13px;
    line-height: 1.9;
    color: #777;
}

.projects {
    background: #202020;
    color: white;
}

.projects .eyebrow {
    color: #aaa;
}

.projects .section-heading > p {
    color: #aaa;
}

.project-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 35px 25px;
}

.project {
    overflow: hidden;
}

.project img {
    width: 100%;
    height: 350px;
    display: block;
    object-fit: cover;
    transition: transform .5s;
}

.project:hover img {
    transform: scale(1.03);
}

.project-large {
    grid-column: span 2;
}

.project-large img {
    height: 520px;
}

.project-wide {
    grid-column: span 2;
}

.project-wide img {
    height: 420px;
}

.project-caption {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-top: 18px;
}

.project-caption h3 {
    font-family: 'Playfair Display', serif;
    font-weight: 400;
    font-size: 21px;
}

.project-caption span {
    font-size: 9px;
    letter-spacing: 2px;
    color: #999;
}

.about {
    display: grid;
    grid-template-columns: 1fr 1fr;
    min-height: 550px;
    background: #292929;
    color: white;
}

.about-image {
    background-image: url("images/front-steps.jpg");
    background-size: cover;
    background-position: center;
    min-height: 450px;
}

.about-content {
    padding: 100px 12%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
}

.about-content h2 {
    font-family: 'Playfair Display', serif;
    font-size: 50px;
    font-weight: 400;
    line-height: 1.2;
    margin-bottom: 25px;
}

.about-content > p:not(.eyebrow) {
    color: #ccc;
    line-height: 2;
    font-size: 14px;
    margin-bottom: 30px;
}

.contact {
    text-align: center;
}

.contact h2 {
    margin-bottom: 25px;
}

.contact > p:not(.eyebrow) {
    color: #777;
    font-size: 14px;
    margin-bottom: 30px;
}

.contact .small-note {
    font-size: 11px !important;
    margin-top: 15px;
}

footer {
    background: #f2f2f0;
    padding: 45px 7%;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.footer-logo {
    font-size: 18px;
}

footer p,
footer > a:last-child {
    color: #777;
    font-size: 10px;
    letter-spacing: 1px;
    text-decoration: none;
}

@media (max-width: 800px) {
    .header {
        height: auto;
        padding: 25px 6%;
        flex-direction: column;
        gap: 22px;
    }

    nav {
        gap: 15px;
        flex-wrap: wrap;
        justify-content: center;
    }

    nav a {
        font-size: 9px;
    }

    .hero {
        height: 600px;
    }

    .hero-content {
        padding: 0 7%;
    }

    .section-padding {
        padding: 75px 7%;
    }

    .service-grid {
        grid-template-columns: 1fr 1fr;
    }

    .section-heading {
        display: block;
    }

    .section-heading > p {
        margin-top: 15px;
    }

    .about {
        grid-template-columns: 1fr;
    }

    .about-content {
        padding: 70px 8%;
    }

    footer {
        flex-direction: column;
        gap: 25px;
        text-align: center;
    }
}

@media (max-width: 500px) {
    .service-grid,
    .project-grid {
        grid-template-columns: 1fr;
    }

    .project-large,
    .project-wide {
        grid-column: span 1;
    }

    .project img,
    .project-large img,
    .project-wide img {
        height: 300px;
    }

    .hero-bottom {
        font-size: 8px;
    }
}
