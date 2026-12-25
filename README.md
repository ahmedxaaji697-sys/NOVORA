{
  "name": "novara-website",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.3.4",
    "vite": "^6.0.5"
  }
}<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#241018" />
  <title>NOVARA — Build. Create. Grow.</title>
</head>
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
</html>import React from "react";
import { createRoot } from "react-dom/client";
import App from "./App.jsx";
import "./styles.css";

createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);import { useState } from "react";

const services = [
  {
    number: "01",
    title: "Web Design",
    description: "Modern websites that help your business stand out.",
    icon: "◫"
  },
  {
    number: "02",
    title: "Graphic Design",
    description: "Creative designs and visual identities people remember.",
    icon: "✳"
  },
  {
    number: "03",
    title: "AI Solutions",
    description: "Smart AI tools that make everyday work easier.",
    icon: "⌘"
  }
];

function App() {
  const [menuOpen, setMenuOpen] = useState(false);
  const [sent, setSent] = useState(false);

  function handleSubmit(event) {
    event.preventDefault();
    setSent(true);
    event.currentTarget.reset();
  }

  return (
    <>
      <header className="header">
        <a className="logo" href="#home">N<span>OVARA.</span></a>

        <button
          className="menu-button"
          onClick={() => setMenuOpen(!menuOpen)}
        >
          ☰
        </button>

        <nav className={menuOpen ? "nav active" : "nav"}>
          <a href="#home" onClick={() => setMenuOpen(false)}>Home</a>
          <a href="#services" onClick={() => setMenuOpen(false)}>Services</a>
          <a href="#about" onClick={() => setMenuOpen(false)}>About</a>
          <a href="#contact" onClick={() => setMenuOpen(false)}>Contact</a>
        </nav>
      </header>

      <main>
        <section className="hero" id="home">
          <div className="hero-content">
            <p className="eyebrow">DIGITAL STUDIO</p>

            <h1>
              Ideas into
              <br />
              <em>impact.</em>
            </h1>

            <p className="description">
              We create thoughtful digital experiences that help
              ambitious people and businesses move forward.
            </p>

            <a className="gold-button" href="#services">
              Explore our services ↗
            </a>
          </div>

          <div className="hero-art">
            <div className="circle">
              <span>N</span>
            </div>
            <p>BUILD WHAT'S NEXT ✳</p>
          </div>
        </section>

        <section className="services" id="services">
          <p className="eyebrow">WHAT WE DO</p>

          <h2>
            Small ideas.
            <br />
            <em>Big possibilities.</em>
          </h2>

          <div className="service-grid">
            {services.map((service) => (
              <article className="service-card" key={service.number}>
                <span className="number">{service.number}</span>
                <span className="service-icon">{service.icon}</span>

                <h3>{service.title}</h3>
                <p>{service.description}</p>

                <a href="#contact">LET'S CREATE ↗</a>
              </article>
            ))}
          </div>
        </section>

        <section className="about" id="about">
          <p className="eyebrow">ABOUT NOVARA</p>

          <h2>
            Curiosity is our
            <br />
            <em>starting point.</em>
          </h2>

          <p>
            NOVARA is a digital studio concept built around one
            simple belief: good ideas deserve thoughtful execution.
            We combine design, technology and curiosity.
          </p>
        </section>

        <section className="contact" id="contact">
          <div>
            <p className="eyebrow">YOUR NEXT MOVE</p>
            <h2>
              Let's make
              <br />
              <em>something matter.</em>
            </h2>
          </div>

          <form onSubmit={handleSubmit}>
            <label>Your name</label>
            <input type="text" placeholder="Your name" required />

            <label>Your email</label>
            <input type="email" placeholder="you@example.com" required />

            <label>Your message</label>
            <textarea placeholder="Tell us about your idea..." required />

            <button className="gold-button" type="submit">
              Send message ↗
            </button>

            {sent && (
              <p className="success">
                Thank you! This is a demo form.
              </p>
            )}

            <small>Demo form — messages are not sent or stored.</small>
          </form>
        </section>
      </main>

      <footer>
        <a className="logo" href="#home">N<span>OVARA.</span></a>
        <p>BUILD. CREATE. GROW.</p>
        <small>© {new Date().getFullYear()} NOVARA. Practice project.</small>
      </footer>
    </>
  );
}

export default App;@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;1,500&display=swap');

:root {
  --wine: #241018;
  --wine-light: #351723;
  --gold: #c9a45d;
  --cream: #f5efe8;
  --muted: #b8a9aa;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--wine);
  color: var(--cream);
  font-family: "DM Sans", sans-serif;
}

a {
  color: inherit;
  text-decoration: none;
}

.header {
  height: 85px;
  padding: 0 7%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid #ffffff20;
}

.logo {
  color: var(--gold);
  font-weight: 700;
  letter-spacing: 3px;
  font-size: 20px;
}

.logo span {
  color: var(--cream);
}

.nav {
  display: flex;
  gap: 35px;
}

.nav a {
  color: var(--muted);
  font-size: 13px;
}

.nav a:hover {
  color: var(--gold);
}

.menu-button {
  display: none;
}

.hero {
  min-height: 620px;
  padding: 100px 8%;
  display: grid;
  grid-template-columns: 1fr 1fr;
  align-items: center;
  gap: 40px;
}

.eyebrow {
  color: var(--gold);
  font-size: 11px;
  letter-spacing: 4px;
  margin-bottom: 25px;
}

h1, h2 {
  font-size: clamp(48px, 7vw, 85px);
  font-weight: 500;
  line-height: 1.05;
  letter-spacing: -3px;
}

h1 em, h2 em {
  color: var(--gold);
  font-family: "Playfair Display", serif;
}

.description {
  max-width: 400px;
  color: var(--muted);
  line-height: 1.9;
  margin: 25px 0 35px;
  font-size: 14px;
}

.gold-button {
  display: inline-block;
  background: var(--gold);
  color: var(--wine);
  border: none;
  padding: 16px 23px;
  font-weight: 700;
  font-size: 12px;
  cursor: pointer;
}

.hero-art {
  height: 400px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 30px;
}

.circle {
  width: 230px;
  height: 230px;
  border: 1px solid var(--gold);
  border-radius: 50%;
  display: grid;
  place-items: center;
  background: radial-gradient(circle, #58303b, var(--wine));
  box-shadow: 0 0 90px #c9a45d20;
}

.circle span {
  font: 140px "Playfair Display", serif;
  color: var(--gold);
}

.hero-art p {
  font-size: 10px;
  letter-spacing: 4px;
  color: var(--gold);
}

.services {
  padding: 100px 8%;
  border-top: 1px solid #ffffff20;
}

.services h2, .about h2, .contact h2 {
  margin-bottom: 50px;
}

.service-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  border-top: 1px solid #ffffff30;
  border-bottom: 1px solid #ffffff30;
}

.service-card {
  padding: 30px 25px;
  position: relative;
}

.service-card + .service-card {
  border-left: 1px solid #ffffff30;
}

.number, .service-icon {
  color: var(--gold);
}

.service-icon {
  float: right;
  font-size: 25px;
}

.service-card h3 {
  font: 25px "Playfair Display", serif;
  margin: 45px 0 15px;
}

.service-card p {
  color: var(--muted);
  font-size: 13px;
  line-height: 1.8;
  min-height: 70px;
}

.service-card a {
  display: inline-block;
  margin-top: 25px;
  color: var(--gold);
  font-size: 10px;
  letter-spacing: 2px;
}

.about {
  padding: 100px 8%;
  border-top: 1px solid #ffffff20;
}

.about > p:last-child {
  color: var(--muted);
  max-width: 600px;
  line-height: 1.9;
}

.contact {
  padding: 100px 8%;
  border-top: 1px solid #ffffff20;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 70px;
}

.contact form {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.contact label {
  font-size: 12px;
  color: var(--muted);
}

.contact input, .contact textarea {
  background: transparent;
  border: none;
  border-bottom: 1px solid #ffffff40;
  padding: 12px 0;
  color: white;
  font: inherit;
  outline: none;
}

.contact input:focus, .contact textarea:focus {
  border-color: var(--gold);
}

.contact textarea {
  min-height: 90px;
  resize: vertical;
}

.contact form button {
  align-self: flex-start;
  margin-top: 15px;
}

.contact small, .success {
  font-size: 11px;
  color: var(--muted);
}

.success {
  color: var(--gold);
}

footer {
  border-top: 1px solid #ffffff20;
  padding: 35px 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

footer p, footer small {
  color: var(--muted);
  font-size: 10px;
}

@media (max-width: 700px) {
  .header {
    padding: 0 6%;
  }

  .menu-button {
    display: block;
    background: none;
    color: white;
    border: none;
    font-size: 25px;
  }

  .nav {
    display: none;
    position: absolute;
    top: 85px;
    left: 0;
    width: 100%;
    padding: 25px;
    background: var(--wine-light);
    flex-direction: column;
  }

  .nav.active {
    display: flex;
  }

  .hero {
    grid-template-columns: 1fr;
    padding: 75px 7%;
  }

  .hero-art {
    height: 300px;
  }

  .circle {
    width: 180px;
    height: 180px;
  }

  .circle span {
    font-size: 110px;
  }

  .services, .about, .contact {
    padding: 75px 7%;
  }

  .service-grid {
    grid-template-columns: 1fr;
  }

  .service-card + .service-card {
    border-left: none;
    border-top: 1px solid #ffffff30;
  }

  .contact {
    grid-template-columns: 1fr;
    gap: 40px;
  }

  footer {
    flex-direction: column;
    align-items: flex-start;
  }
}