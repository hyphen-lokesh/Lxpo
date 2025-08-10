# Lxpo
My website is of telling people what best clothes you can get online
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>LXPO — Fine Clothing</title>
  <style>
    :root{--accent:#d6336c;--muted:#6b6b6b;--bg:#fff;--card:#fbfbfb}
    *{box-sizing:border-box}
    body{font-family:Inter, system-ui, Arial; margin:0;background:linear-gradient(180deg,#fff 0%,#f6f6f8 100%);color:#111}
    header{display:flex;align-items:center;gap:16px;padding:20px 28px;background:transparent}
    .logo{display:flex;align-items:center;gap:14px}
    .logo img{width:84px;height:64px;object-fit:cover;border-radius:8px;box-shadow:0 6px 18px rgba(16,24,40,0.06)}
    .brand{line-height:1}
    .brand h1{margin:0;font-size:20px;letter-spacing:1px}
    .brand p{margin:2px 0 0 0;color:var(--muted);font-size:13px}

    main{padding:22px}
    .intro{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:center;padding:12px 18px;background:linear-gradient(90deg,rgba(214,51,108,0.06),rgba(214,51,108,0.02));border-radius:12px;margin-bottom:18px}
    .intro h2{margin:0;font-size:18px}
    .intro p{margin:6px 0 0 0;color:var(--muted);font-size:14px}

    .grid{display:grid;grid-template-columns:repeat(4,1fr);gap:18px;margin-top:16px}
    .card{background:var(--card);border-radius:12px;padding:12px;box-shadow:0 6px 18px rgba(16,24,40,0.04);display:flex;flex-direction:column}
    .card img{width:100%;height:200px;object-fit:cover;border-radius:8px}
    .meta{padding:10px 6px;flex:1;display:flex;flex-direction:column}
    .meta h3{margin:0;font-size:16px}
    .meta .desc{color:var(--muted);font-size:13px;margin-top:6px;flex:1}
    .meta .specs{display:flex;justify-content:space-between;align-items:center;margin-top:10px}
    .price{font-weight:700;color:var(--accent)}
    .material{font-size:13px;color:var(--muted)}

    footer{padding:18px;text-align:center;color:var(--muted);font-size:14px}

    @media (max-width:900px){.grid{grid-template-columns:repeat(2,1fr)}}
    @media (max-width:520px){.grid{grid-template-columns:1fr}.logo img{width:64px;height:48px}.intro{flex-direction:column;align-items:flex-start}}
  </style>
</head>
<body>
  <header>
    <div class="logo">
      <img src="logo.jpg" alt="LXPO logo" />
      <div class="brand">
        <h1>LXPO</h1>
        <p>Made by Lokesh Rathour</p>
      </div>
    </div>
  </header>

  <main>
    <div class="intro">
      <div>
        <h2>Best Clothes & Material Guide</h2>
        <p>Discover stylish picks, clear pricing, and the best-suited materials for every occasion.</p>
      </div>
    </div>

    <section class="grid" id="catalog">
      <article class="card">
        <img src="item1.jpg" alt="White Cotton Shirt" />
        <div class="meta">
          <h3>Classic White Shirt</h3>
          <div class="desc">A versatile staple — breathable and great for formal or smart-casual looks.</div>
          <div class="specs">
            <div class="material">Material: 100% Cotton</div>
            <div class="price">₹799</div>
          </div>
        </div>
      </article>

      <article class="card">
        <img src="item2.jpg" alt="Denim Jeans" />
        <div class="meta">
          <h3>Regular Denim Jeans</h3>
          <div class="desc">Durable everyday jeans with a comfortable mid-rise fit.</div>
          <div class="specs">
            <div class="material">Material: Cotton + Elastane</div>
            <div class="price">₹1,299</div>
          </div>
        </div>
      </article>

      <article class="card">
        <img src="item3.jpg" alt="Summer Dress" />
        <div class="meta">
          <h3>Floral Summer Dress</h3>
          <div class="desc">Lightweight and airy — ideal for hot days and outdoor events.</div>
          <div class="specs">
            <div class="material">Material: Chiffon</div>
            <div class="price">₹1,499</div>
          </div>
        </div>
      </article>

      <article class="card">
        <img src="item4.jpg" alt="Winter Jacket" />
        <div class="meta">
          <h3>Winter Warm Jacket</h3>
          <div class="desc">Cozy and insulated, perfect for cold seasons.</div>
          <div class="specs">
            <div class="material">Material: Wool Blend</div>
            <div class="price">₹2,199</div>
          </div>
        </div>
      </article>
    </section>
  </main>

  <footer>
    © 2025 LXPO — Made by Lokesh Rathour
  </footer>
</body>
</html>
