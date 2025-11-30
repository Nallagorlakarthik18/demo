<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Smart Farming Awareness Portal - Advanced Version</title>

  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; color: #fff; }

    /* Background video */
    #bgVideo {
      position: fixed;
      top: 0; left: 0;
      width: 100%; height: 100%;
      object-fit: cover;
      z-index: -1;
      filter: brightness(0.30);
    }

    header {
      background: rgba(0, 0, 0, 0.75);
      padding: 18px;
      text-align: center;
      font-size: 34px;
      font-weight: bold;
      letter-spacing: 1px;
    }

    nav {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 20px;
      background: rgba(0, 0, 0, 0.6);
      padding: 12px;
    }

    nav a {
      color: #fff;
      text-decoration: none;
      padding: 10px 20px;
      font-weight: bold;
      transition: 0.3s;
      font-size: 16px;
      border-radius: 6px;
    }

    nav a.active, nav a:hover {
      background: #00ff88;
      color: #000;
    }

    section {
      display: none;
      padding: 40px;
      min-height: 85vh;
      background: rgba(0, 0, 0, 0.55);
      margin: 25px auto;
      width: 92%;
      max-width: 1200px;
      border-radius: 15px;
      line-height: 1.9;
      font-size: 18px;
    }

    section.active { display: block; }

    h1 { margin-bottom: 20px; color: #00ff88; font-size: 30px; font-weight: bold; }
    h2 { color: #ffdd55; margin-top: 20px; }

    .info-box {
      background: rgba(255, 255, 255, 0.15);
      padding: 18px;
      border-radius: 12px;
      margin-top: 10px;
      border-left: 5px solid #00ff88;
    }

    .form-box {
      background: rgba(255, 255, 255, 0.15);
      padding: 30px;
      width: 380px;
      max-width: 90%;
      margin: auto;
      border-radius: 12px;
    }

    input {
      width: 100%;
      padding: 12px;
      border: none;
      margin: 12px 0;
      border-radius: 5px;
    }

    button {
      width: 100%;
      padding: 12px;
      background: #00ff88;
      border: none;
      border-radius: 5px;
      font-size: 17px;
      cursor: pointer;
      margin-top: 10px;
      transition: 0.3s;
    }

    button:hover {
      background: #00cc66;
    }

    a.learn {
      color: #80ffea;
      font-weight: bold;
      text-decoration: underline;
    }

    /* Responsive design */
    @media (max-width: 768px) {
      nav { flex-direction: column; gap: 10px; }
      section { padding: 20px; width: 95%; }
      .form-box { width: 100%; }
    }
  </style>
</head>
<body>

<!-- Background Video -->
<video autoplay muted loop id="bgVideo">
  <source src="your-video.mp4" type="video/mp4">
</video>

<header>🌾 Smart Farming Awareness Portal (Advanced)</header>

<nav id="mainNav" style="display:none;">
  <a href="#" onclick="navigate('home')" id="nav-home">Home</a>
  <a href="#" onclick="navigate('problems')" id="nav-problems">Problem Statement</a>
  <a href="#" onclick="navigate('ai')" id="nav-ai">Role of AI</a>
  <a href="#" onclick="navigate('iot')" id="nav-iot">IoT Sensors</a>
  <a href="#" onclick="navigate('drones')" id="nav-drones">Drones</a>
  <a href="#" onclick="navigate('irrigation')" id="nav-irrigation">Smart Irrigation</a>
  <a href="#" onclick="navigate('robotics')" id="nav-robotics">Robotics</a>
  <a href="#" onclick="navigate('gis')" id="nav-gis">GIS & Satellite</a>
  <a href="#" onclick="navigate('schemes')" id="nav-schemes">Govt Schemes</a>
  <a href="#" onclick="navigate('stories')" id="nav-stories">Success Stories</a>
  <a href="#" onclick="navigate('benefits')" id="nav-benefits">Benefits</a>
  <a href="#" onclick="navigate('contact')" id="nav-contact">Contact</a>
  <a href="#" onclick="logout()">Logout</a>
</nav>

<!-- LOGIN SECTION -->
<section id="login" class="active">
  <div class="form-box">
    <h2>Login</h2>
    <input type="text" id="loginUser" placeholder="Username">
    <input type="password" id="loginPass" placeholder="Password">
    <button onclick="doLogin()">Login</button>
    <p style="text-align:center; margin-top:10px;">Don't have an account? <a href="#" onclick="showSection('register')">Register</a></p>
    <p id="msgLogin" style="color:#ff8080; margin-top:10px;"></p>
  </div>
</section>

<!-- REGISTER SECTION -->
<section id="register">
  <div class="form-box">
    <h2>Create Account</h2>
    <input type="text" id="regUser" placeholder="Enter Username">
    <input type="password" id="regPass" placeholder="Enter Password">
    <button onclick="doRegister()">Register</button>
    <p style="text-align:center; margin-top:10px;">Already have account? <a href="#" onclick="showSection('login')">Login</a></p>
    <p id="msgRegister" style="color:#80ff80; margin-top:10px;"></p>
  </div>
</section>

<!-- HOME -->
<section id="home">
  <h1>Welcome to Smart Farming 2.0</h1>
  <div class="info-box">
    Smart Farming uses AI, IoT, Robotics, GIS Mapping, Satellite Imaging, Automation, and Drone Technology to create a modern, data-driven farming ecosystem. Farmers get accurate predictions, disease alerts, soil and crop analysis, and resource optimization.
  </div>

  <h2>Learn More🌐</h2>
  <div class="info-box">
    Explore Smart Farming on Wikipedia → <a class="learn" href="https://en.wikipedia.org/wiki/Smart_farming" target="_blank">Smart Farming – Wikipedia</a>
  </div>
</section>

<!-- PROBLEM STATEMENT -->
<section id="problems">
  <h1>Challenges in Traditional Farming</h1>
  <div class="info-box">
    Traditional farming methods face numerous challenges that threaten food security, farmer livelihoods, and environmental sustainability. These issues include inefficient resource use, unpredictable weather, labor shortages, and rising costs. Smart farming technologies address these problems by providing data-driven solutions for precision agriculture.
  </div>

  <h2>Key Problems</h2>
  <div class="info-box">
    🌧 <strong>Water Scarcity:</strong> Over 70% of freshwater is used in agriculture, leading to shortages and inefficient irrigation.<br>
    🐛 <strong>Pest and Disease Management:</strong> Manual detection often fails, resulting in crop losses up to 40%.<br>
    🌡 <strong>Climate Change Impacts:</strong> Unpredictable weather patterns cause droughts, floods, and reduced yields.<br>
    👥 <strong>Labor Shortages:</strong> Aging farmer populations and migration lead to high labor costs and delayed operations.<br>
    💰 <strong>Rising Costs:</strong> Fertilizers, pesticides, and energy expenses are increasing without proportional yield gains.<br>
    🌱 <strong>Soil Degradation:</strong> Overuse of chemicals depletes soil health and reduces long-term productivity.
  </div>

  <h2>How Smart Farming Helps</h2>
  <div class="info-box">
    By integrating AI, IoT, and automation, smart farming optimizes resources, predicts issues, and enhances decision-making. Explore the sections below to learn how these technologies solve these challenges.
  </div>
</section>

<!-- AI ROLE -->
<section id="ai">
  <h1>Artificial Intelligence in Agriculture</h1>

  <h2>1️⃣ Crop Disease Detection</h2>
  <div class="info-box">AI scans leaves and detects more than 50+ types of diseases with high accuracy. Useful mobile apps: Plantix, AgriAI.</div>

  <h2>2️⃣ Weather Forecasting</h2>
  <div class="info-box">AI predicts rainfall, storms, drought, humidity, heatwaves, and provides early alerts to prevent crop loss.</div>

  <h2>3️⃣ Soil Health Monitoring</h2>
  <div class="info-box">AI systems identify NPK nutrition levels, salinity, and recommend fertilizers.</div>

  <h2>4️⃣ Yield Prediction</h2>
  <div class="info-box">AI uses satellite data + machine learning to estimate crop production weeks in advance.</div>
</section>

<!-- IOT SENSORS -->
<section id="iot">
  <h1>IoT Sensors in Smart Farming</h1>
  <div class="info-box">IoT (Internet of Things) sensors continuously monitor soil moisture, humidity, temperature, rainfall, and pH level.</div>

  <h2>Types of IoT Sensors</h2>
  <div class="info-box">🌡 Temperature Sensors<br>💧 Moisture Sensors<br>🌦 Rainfall Sensors<br>🧪 pH Sensors<br>🌬 Air Quality Sensors</div>

  <h2>Advantages</h2>
  <div class="info-box">✔ Live data<br>✔ Automatic irrigation<br>✔ Prevents overwatering<br>✔ Saves electricity & water</div>
</section>

<!-- DRONES -->
<section id="drones">
  <h1>Drones in Modern Agriculture</h1>
  <div class="info-box">Drones help monitor crop health, spray pesticides, map farmlands, and gather aerial data.</div>

  <h2>Benefits</h2>
  <div class="info-box">✔ Covers large farms quickly<br>✔ Reduces labour cost<br>✔ Accurate spraying<br>✔ Real-time field mapping</div>
</section>

<!-- IRRIGATION -->
<section id="irrigation">
  <h1>Smart Irrigation Technology</h1>
  <div class="info-box">AI + IoT based irrigation provides water only when the soil needs it. Helps save 50–70% water.</div>

  <h2>Systems Used</h2>
  <div class="info-box">💧 Drip Irrigation<br>💧 Sprinkler Irrigation<br>💧 Automated Water Valves<br>💧 Moisture-Triggered Pumps</div>
</section>

<!-- ROBOTICS -->
<section id="robotics">
  <h1>Robotics in Agriculture</h1>
  <div class="info-box">Robots help farmers by doing tasks like planting, harvesting, weeding, and pesticide spraying.</div>

  <h2>Most Popular Farm Robots</h2>
  <div class="info-box">🤖 Harvesting Robots<br>🤖 Seed Planting Robots<br>🤖 Weeding Robots<br>🤖 Sorting Robots</div>
</section>

<!-- GIS & Satellite Mapping -->
<section id="gis">
  <h1>GIS & Satellite Mapping</h1>
  <div class="info-box">Geographic Information Systems (GIS) and satellites provide real‑time images of crop health, soil stress, water logging, pest spread, and vegetation index (NDVI).</div>
  <h2>Benefits</h2>
  <div class="info-box">✔ Early problem detection<br>✔ Accurate farm boundaries<br>✔ Smart crop rotation planning<br>✔ Reduces fertilizer and pesticide waste</div>
</section>

<!-- Government Schemes -->
<section id="schemes">
  <h1>Government Schemes for Farmers</h1>
  <div class="info-box">The Indian Government provides multiple schemes to support farmers financially and technologically.</div>

  <h2>Major Schemes</h2>
  <div class="info-box">🇮🇳 PM Kisan Samman Nidhi<br>🌾 PM Fasal Bima Yojana (Crop Insurance)<br>💧 PM Krishi Sinchai Yojana (Irrigation)<br>🔬 Digital Agriculture Mission<br>🚜 Subsidy on Drones & Machinery</div>
</section>

<!-- Success Stories -->
<section id="stories">
  <h1>Farmer Success Stories</h1>
  <div class="info-box">Real examples of farmers using AI, IoT, and robotics to increase yield up to 70%.</div>

  <h2>Example</h2>
  <div class="info-box">👨‍🌾 Ramesh from Maharashtra used drone spraying and increased cotton productivity by 45% while reducing pesticide use by 60%.</div>
</section>

<!-- BENEFITS -->
<section id="benefits">
  <h1>Why Smart Farming Matters</h1>
  <div class="info-box">⭐ Up to 60% growth in crop yield<br>⭐ Saves 70% water<br>⭐ Reduces fertilizer usage<br>⭐ Minimizes labour<br>⭐ Accurate decision making</div>
</section>

<!-- CONTACT -->
<section id="contact">
  <h1>Contact Us</h1>
  <div class="info-box">📞 +91 98765 43210<br>📧 help@smartfarming.com<br>🏡 Hyderabad, Telangana</div>
</section>

<script>
  function showSection(id) {
    document.querySelectorAll("section").forEach(sec => sec.classList.remove("active"));
    document.getElementById(id).classList.add("active");
  }

  function navigate(id) {
    showSection(id);
    document.querySelectorAll("nav a").forEach(a => a.classList.remove("active"));
    document.getElementById("nav-" + id).classList.add("active");
  }

  function doLogin() {
    let u = document.getElementById("loginUser").value.trim();
    let p = document.getElementById("loginPass").value.trim();
    if (u === "" || p === "") {
      document.getElementById("msgLogin").innerText = "Enter valid details";
      return;
    }
    document.getElementById("mainNav").style.display = "flex";
    navigate('home');
  }

  function doRegister() {
    let u = document.getElementById("regUser").value.trim();
    let p = document.getElementById("regPass").value.trim();
    if (u === "" || p === "") {
      document.getElementById("msgRegister").innerText = "Please enter valid details.";
      return;
    }
    document.getElementById("msgRegister").innerText = "Registration Successful!";
  }

  function logout() {
    document.getElementById("mainNav").style.display = "none";
    showSection("login");
  }
</script>

<!-- Footer -->
<footer style="text-align:center; padding:20px; background:rgba(0,0,0,0.6); color:#ccc; margin-top:30px;">
  © 2025 Smart Farming Portal • Learn More on <a href="https://en.wikipedia.org/wiki/Smart_farming" target="_blank" style="color:#00ff88;">Wikipedia</a>
</footer>

</body>
</html>
