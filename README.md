<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Electrical Engineering Portfolio</title>
  <link href="https://googleapis.com" rel="stylesheet">
  <style>
    :root {
      --bg-dark: #0a0e17;
      --bg-card: #111827;
      --accent-cyan: #00f0ff;
      --accent-amber: #f59e0b;
      --text-main: #f3f4f6;
      --text-muted: #9ca3af;
      --border-glow: rgba(0, 240, 255, 0.25);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.6;
      /* Subtle PCB-style dot matrix background */
      background-image: radial-gradient(rgba(0, 240, 255, 0.12) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    code, .mono {
      font-family: 'JetBrains Mono', monospace;
    }

    /* Navigation */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1.5rem 8%;
      background: rgba(10, 14, 23, 0.85);
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 100;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }

    .logo {
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700;
      font-size: 1.2rem;
      color: var(--accent-cyan);
      letter-spacing: 1px;
    }

    .nav-links a {
      color: var(--text-muted);
      text-decoration: none;
      margin-left: 2rem;
      font-size: 0.95rem;
      transition: color 0.3s;
    }

    .nav-links a:hover {
      color: var(--accent-cyan);
    }

    /* Hero Section */
    .hero {
      max-width: 1100px;
      margin: 0 auto;
      padding: 6rem 2rem 4rem;
      text-align: left;
    }

    .status-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(0, 240, 255, 0.1);
      border: 1px solid var(--border-glow);
      color: var(--accent-cyan);
      padding: 6px 14px;
      border-radius: 999px;
      font-size: 0.85rem;
      margin-bottom: 1.5rem;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      background: var(--accent-cyan);
      border-radius: 50%;
      box-shadow: 0 0 8px var(--accent-cyan);
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0% { opacity: 1; }
      50% { opacity: 0.3; }
      100% { opacity: 1; }
    }

    h1 {
      font-size: clamp(2.5rem, 5vw, 4.2rem);
      font-weight: 800;
      line-height: 1.15;
      margin-bottom: 1.2rem;
      background: linear-gradient(90deg, #ffffff, #9ca3af);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero p {
      max-width: 650px;
      font-size: 1.15rem;
      color: var(--text-muted);
      margin-bottom: 2.5rem;
    }

    .btn-group {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .btn {
      padding: 0.85rem 1.8rem;
      border-radius: 8px;
      font-weight: 600;
      text-decoration: none;
      transition: all 0.3s ease;
      font-size: 0.95rem;
    }

    .btn-primary {
      background: var(--accent-cyan);
      color: #05080f;
      box-shadow: 0 0 20px rgba(0, 240, 255, 0.3);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 0 30px rgba(0, 240, 255, 0.6);
    }

    .btn-secondary {
      border: 1px solid rgba(255, 255, 255, 0.2);
      color: var(--text-main);
    }

    .btn-secondary:hover {
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
    }

    /* Section Containers */
    section {
      max-width: 1100px;
      margin: 0 auto;
      padding: 4rem 2rem;
    }

    .section-header {
      display: flex;
      align-items: center;
      gap: 1rem;
      margin-bottom: 2.5rem;
    }

    .section-header h2 {
      font-size: 1.8rem;
      font-weight: 700;
    }

    .section-line {
      flex-grow: 1;
      height: 1px;
      background: linear-gradient(90deg, var(--accent-cyan), transparent);
    }

    /* Skills / Tech Stack */
    .skills-grid {
      display: flex;
      flex-wrap: wrap;
      gap: 0.75rem;
    }

    .skill-tag {
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.1);
      padding: 0.6rem 1.1rem;
      border-radius: 6px;
      font-size: 0.9rem;
      color: var(--text-main);
      transition: border-color 0.3s;
    }

    .skill-tag:hover {
      border-color: var(--accent-amber);
      color: var(--accent-amber);
    }

    /* Projects Grid */
    .projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 2rem;
    }

    .project-card {
      background: var(--bg-card);
      border: 1px solid rgba(255, 255, 255, 0.08);
      border-radius: 12px;
      padding: 1.8rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.3s ease, border-color 0.3s ease, box-shadow 0.3s ease;
    }

    .project-card:hover {
      transform: translateY(-6px);
      border-color: var(--accent-cyan);
      box-shadow: 0 12px 30px -10px rgba(0, 240, 255, 0.2);
    }

    .project-type {
      font-size: 0.8rem;
      color: var(--accent-amber);
      text-transform: uppercase;
      letter-spacing: 1px;
      margin-bottom: 0.5rem;
    }

    .project-card h3 {
      font-size: 1.35rem;
      margin-bottom: 0.8rem;
    }

    .project-card p {
      color: var(--text-muted);
      font-size: 0.95rem;
      margin-bottom: 1.5rem;
    }

    .tech-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .tech-list span {
      font-size: 0.78rem;
      background: rgba(0, 240, 255, 0.08);
      color: var(--accent-cyan);
      padding: 4px 10px;
      border-radius: 4px;
    }

    .project-links a {
      color: var(--text-main);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      margin-right: 1.2rem;
    }

    .project-links a:hover {
      color: var(--accent-cyan);
      text-decoration: underline;
    }

    /* Footer */
    footer {
      text-align: center;
      padding: 3rem 1rem;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      color: var(--text-muted);
      font-size: 0.9rem;
    }
  </style>
</head>
<body>

  <nav>
    <div class="logo">&lt;YOUR_NAME /&gt;</div>
    <div class="nav-links">
      <a href="#projects">Projects</a>
      <a href="#skills">Toolkit</a>
      <a href="#contact">Contact</a>
    </div>
  </nav>

  <header class="hero">
    <div class="status-badge mono">
      <span class="pulse-dot"></span> SYSTEM ONLINE // ELECTRICAL ENGINEER
    </div>
    <h1>Designing Hardware &amp; Embedded Systems That Power the Future.</h1>
    <p>
      Hi, I'm <strong>[Your Name]</strong>. I specialize in PCB design, power electronics, FPGA development, and firmware architecture—bridging the gap between raw silicon and real-world applications.
    </p>
    <div class="btn-group">
      <a href="#projects" class="btn btn-primary">Explore Schematics &amp; Builds</a>
      <a href="https://github.com" target="_blank" class="btn btn-secondary mono">GitHub Profile &rarr;</a>
    </div>
  </header>

  <section id="projects">
    <div class="section-header">
      <h2>Featured Hardware &amp; Firmware Projects</h2>
      <div class="section-line"></div>
    </div>

    <div class="projects-grid">
      <!-- Project 1 -->
      <article class="project-card">
        <div>
          <div class="project-type mono">01 // POWER ELECTRONICS</div>
          <h3>High-Efficiency BLDC Motor Controller</h3>
          <p>Designed a 4-layer custom PCB capable of driving 48V brushless DC motors at up to 30A continuous current with field-oriented control (FOC) and regenerative braking.</p>
        </div>
        <div>
          <div class="tech-list mono">
            <span>Altium Designer</span>
            <span>STM32</span>
            <span>C++</span>
            <span>MOSFET Gate Drive</span>
          </div>
          <div class="project-links mono">
            <a href="#">[Schematics]</a>
            <a href="#">[Source Code]</a>
          </div>
        </div>
      </article>

      <!-- Project 2 -->
      <article class="project-card">
        <div>
          <div class="project-type mono">02 // FPGA &amp; DSP</div>
          <h3>Real-Time Audio Spectrum Analyzer</h3>
          <p>Implemented a 1024-point Fast Fourier Transform (FFT) pipeline in Verilog on a Xilinx Artix-7 FPGA to process I2S audio and drive a 60FPS VGA waterfall display.</p>
        </div>
        <div>
          <div class="tech-list mono">
            <span>Verilog</span>
            <span>Vivado</span>
            <span>Artix-7 FPGA</span>
            <span>DSP</span>
          </div>
          <div class="project-links mono">
            <a href="#">[GitHub Repo]</a>
            <a href="#">[Demo Video]</a>
          </div>
        </div>
      </article>

      <!-- Project 3 -->
      <article class="project-card">
        <div>
          <div class="project-type mono">03 // IOT &amp; EMBEDDED</div>
          <h3>Solar Microgrid Telemetry Node</h3>
          <p>Built an ultra-low-power wireless sensor node monitoring battery health, MPPT efficiency, and inverter load over LoRaWAN with a 5-year battery life target.</p>
        </div>
        <div>
          <div class="tech-list mono">
            <span>KiCad</span>
            <span>ESP32</span>
            <span>LoRaWAN</span>
            <span>FreeRTOS</span>
          </div>
          <div class="project-links mono">
            <a href="#">[PCB Layout]</a>
            <a href="#">[Documentation]</a>
          </div>
