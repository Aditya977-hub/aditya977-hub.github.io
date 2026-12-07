<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kumar Aditya Srivastava | Experimental Magnetism & Materials</title>
  <style>
    :root {
      --bg: #f8fafc;
      --surface: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --accent: #1d4ed8;
      --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }
    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 10;
    }
    nav {
      max-width: 960px;
      margin: 0 auto;
      padding: 1rem 1.5rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
    }
    nav a {
      color: var(--muted);
      text-decoration: none;
      font-weight: 500;
      margin-left: 1.25rem;
    }
    nav a:hover { color: var(--accent); }
    main { max-width: 960px; margin: 0 auto; padding: 2.5rem 1.5rem; }
    .hero {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2.5rem;
      margin-bottom: 2.5rem;
    }
    .hero h1 { font-size: 2rem; margin-bottom: 0.5rem; }
    .hero p { color: var(--muted); max-width: 680px; margin-bottom: 1.25rem; }
    .btn {
      display: inline-block;
      background: var(--accent);
      color: #fff;
      padding: 0.6rem 1.2rem;
      border-radius: 6px;
      text-decoration: none;
      font-weight: 500;
    }
    section { margin-bottom: 3rem; }
    h2 { font-size: 1.4rem; margin-bottom: 1rem; border-left: 4px solid var(--accent); padding-left: 0.75rem; }
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 1.25rem;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.5rem;
    }
    .card h3 { font-size: 1.1rem; margin-bottom: 0.5rem; color: var(--accent); }
    .scicomm-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 2rem;
    }
    .states {
      display: flex;
      gap: 1rem;
      flex-wrap: wrap;
      margin: 1.25rem 0;
    }
    .state-pill {
      flex: 1 1 240px;
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 8px;
      padding: 1rem;
    }
    footer {
      text-align: center;
      padding: 2rem 1rem;
      color: var(--muted);
      font-size: 0.9rem;
      border-top: 1px solid var(--border);
    }
  </style>
</head>
<body>
  <header>
    <nav>
      <strong>Kumar Aditya Srivastava</strong>
      <div>
        <a href="#research">Research</a>
        <a href="#scicomm">Science Outreach</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <div class="hero">
      <h1>Experimental Magnetism &amp; Quantum Materials</h1>
      <p>
        M.Sc. in Applied Physics specializing in SQUID magnetometry, polarized neutron scattering,
        and thin-film structural characterization for molecular magnetism and spintronics.
      </p>
      <a class="btn" href="#scicomm">Read Science Explainer</a>
    </div>

    <section id="research">
      <h2>Core Experimental &amp; Computational Toolkit</h2>
      <div class="grid">
        <div class="card">
          <h3>Magnetometry &amp; Cryogenics</h3>
          <p>Variable-field, low-temperature SQUID magnetometry (MPMS3) to resolve magnetic ordering, hysteresis, and spin-state transitions.</p>
        </div>
        <div class="card">
          <h3>Scattering &amp; Spectroscopy</h3>
          <p>Polarized small-angle neutron scattering (SANSPOL at ILL), Raman spectroscopy, XRD, and HRTEM for phase and interface analysis.</p>
        </div>
        <div class="card">
          <h3>Data Modeling &amp; Open Science</h3>
          <p>Quantitative analysis and Rietveld refinement using Python, OriginPro, FullProf, and SASView following FAIR data standards.</p>
        </div>
      </div>
    </section>

    <section id="scicomm">
      <h2>Science Communication: Molecular Magnetic Switches</h2>
      <div class="scicomm-box">
        <h3>What Are Spin-Crossover (SCO) Materials?</h3>
        <p>
          Imagine a single molecule acting like a microscopic binary switch. Certain transition-metal complexes—such as
          iron(III) and manganese(III) compounds—can reversibly toggle between two distinct electronic configurations
          when nudged by temperature, light, or pressure.
        </p>
        <div class="states">
          <div class="state-pill">
            <strong>Low-Spin State (OFF / 0)</strong><br />
            Electrons pair up tightly in lower energy orbitals, reducing net magnetic moment and shrinking metal-ligand bond lengths.
          </div>
          <div class="state-pill">
            <strong>High-Spin State (ON / 1)</strong><br />
            Electrons occupy higher orbitals with parallel spins, increasing magnetism and shifting optical color and conductance.
          </div>
        </div>
        <p>
          By anchoring these bistable molecules onto graphene and thin-film surfaces, researchers aim to build ultra-dense
          molecular memory and low-power spintronic devices.
        </p>
      </div>
    </section>

    <section id="contact">
      <h2>Contact &amp; Links</h2>
      <div class="card">
        <p><strong>Email:</strong> kadityasri@gmail.com</p>
        <p><strong>Research Experience:</strong> Charles University (Prague) &bull; ILL Grenoble &bull; NIT Patna</p>
      </div>
    </section>
  </main>

  <footer>
    Designed and built with semantic HTML5 &amp; responsive CSS Grid &bull; 2026
  </footer>
</body>
</html>
