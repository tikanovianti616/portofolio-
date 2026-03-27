<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Portfolio</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      background: #0f172a;
      color: #e2e8f0;
    }

    header {
      text-align: center;
      padding: 50px;
      background: linear-gradient(135deg, #1e293b, #0f172a);
    }

    header h1 {
      margin: 0;
      font-size: 40px;
    }

    header p {
      color: #94a3b8;
    }

    section {
      padding: 40px;
      max-width: 800px;
      margin: auto;
    }

    h2 {
      border-bottom: 2px solid #334155;
      padding-bottom: 10px;
    }

    .card {
      background: #1e293b;
      padding: 20px;
      margin-top: 15px;
      border-radius: 10px;
      transition: 0.3s;
    }

    .card:hover {
      transform: scale(1.03);
    }

    footer {
      text-align: center;
      padding: 20px;
      color: #64748b;
    }
  </style>
</head>

<body>

<header>
  <h1>Tika Novianti</h1>
  <p>Mahasiswa Mekatronika & Kecerdasan Buatan</p>
</header>

<section>
  <h2>About Me</h2>
  <p>Saya adalah mahasiswa yang tertarik pada robotika dan kecerdasan buatan.</p>
</section>

<section>
  <h2>Skills</h2>
  <div class="card">Python</div>
  <div class="card">Arduino</div>
  <div class="card">Dasar Elektronika</div>
</section>

<section>
  <h2>Projects</h2>
  <div class="card">
    <h3>Lampu Otomatis</h3>
    <p>Membuat lampu otomatis menggunakan sensor cahaya.</p>
  </div>

  <div class="card">
    <h3>Mini Robot</h3>
    <p>Robot sederhana yang dapat bergerak menggunakan Arduino.</p>
  </div>
</section>

<section>
  <h2>Contact</h2>
  <p>Email: emaillu@gmail.com</p>
</section>

<footer>
  <p>© 2026 Nama Lu</p>
</footer>

</body>
</html>
