<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Chef Mat Ventures</title>
  <style>
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      margin: 0;
      background: #f8f8f8;
      color: #333;
    }

    header {
      background: #000;
      color: #fff;
      padding: 60px 20px;
      text-align: center;
    }

    header h1 {
      font-size: 2.5em;
      margin: 0;
    }

    nav {
      background: #333;
      text-align: center;
      padding: 10px 0;
    }

    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }

    nav a:hover {
      color: #ffd700;
    }

    section {
      padding: 40px 20px;
      max-width: 1000px;
      margin: auto;
    }

    .section-title {
      font-size: 2em;
      margin-bottom: 20px;
      color: #111;
    }

    .columns {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
    }

    .column {
      flex: 1;
      min-width: 250px;
      background: white;
      padding: 20px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.1);
    }

    footer {
      background: #000;
      color: #fff;
      text-align: center;
      padding: 20px 10px;
      font-size: 0.9em;
    }

    @media (max-width: 600px) {
      header h1 {
        font-size: 1.8em;
      }

      .columns {
        flex-direction: column;
      }
    }
  </style>
</head>
<body>
  <header>
    <h1>Chef Mat Ventures</h1>
    <p>Food. Lifestyle. Property.</p>
  </header>

  <nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <section id="about">
    <h2 class="section-title">About Us</h2>
    <p>
      Chef Mat Ventures is more than a brand—it’s a lifestyle. We create unforgettable food experiences, curate spaces, and inspire elevated living. From gourmet events to lifestyle content and unique property ventures, we connect people through taste, style, and space.
    </p>
  </section>

  <section id="services">
    <h2 class="section-title">Our Services</h2>
    <div class="columns">
      <div class="column">
        <h3>🍽️ Culinary Experiences</h3>
        <p>Private dining, pop-ups, chef collaborations, and gourmet product launches tailored to your taste.</p>
      </div>
      <div class="column">
        <h3>🧘 Lifestyle Content</h3>
        <p>Inspiring people through curated content, brand collaborations, and experiences that reflect modern living.</p>
      </div>
      <div class="column">
        <h3>🏡 Property Ventures</h3>
        <p>Developing food-forward and lifestyle properties—spaces that bring people together and elevate everyday life.</p>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2 class="section-title">Get In Touch</h2>
    <p>Interested in working together or learning more? Email us at <strong>hello@chefmatventures.com</strong></p>
  </section>

  <footer>
    &copy; 2025 Chef Mat Ventures. All rights reserved.
  </footer>
</body>
</html>
