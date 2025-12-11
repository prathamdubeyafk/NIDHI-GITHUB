<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Simple Page</title>
  <style>
    :root{--bg:#f7f7fb;--card:#ffffff;--accent:#2563eb}
    body{margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial;background:var(--bg);color:#111}
    header{background:linear-gradient(90deg,var(--accent),#4f46e5);color:#fff;padding:1.25rem 1rem}
    .container{max-width:900px;margin:2rem auto;padding:1rem}
    .card{background:var(--card);padding:1.25rem;border-radius:12px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
    .btn{display:inline-block;padding:0.5rem 0.9rem;border-radius:8px;background:var(--accent);color:#fff;text-decoration:none;border:none;cursor:pointer}
    footer{margin-top:1.5rem;text-align:center;color:#666;font-size:0.9rem}
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>My Simple Page</h1>
    </div>
  </header>

  <main class="container">
    <section class="card">
      <h2>Welcome</h2>
      <p>This is a minimal HTML template with a little styling and a button that shows a message.</p>
      <button class="btn" id="helloBtn">Say hello</button>
    </section>

    <section class="card" style="margin-top:1rem">
      <h3>Quick Links</h3>
      <ul>
        <li><a href="#" onclick="alert('Replace with real link')">Example link</a></li>
      </ul>
    </section>

    <footer>
      <p>© <span id="year"></span> Simple Page</p>
    </footer>
  </main>

  <script>
    document.getElementById('helloBtn').addEventListener('click', () => {
      alert('Hello — page is working!');
    });
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>
