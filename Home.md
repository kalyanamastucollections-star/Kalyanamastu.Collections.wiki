Welcome to the Kalyanamastu.Collections wiki!

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Kalyanamastu Collections | Saree Shop</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: Georgia, 'Times New Roman', serif;
      background: #fffaf4;
      color: #401329;
    }

    header {
      background: #65152d;
      color: white;
      text-align: center;
      padding: 28px 15px;
      border-bottom: 4px solid #d4af63;
    }

    header h1 { font-size: clamp(27px, 5vw, 42px); }
    header p { color: #f0d9a0; margin-top: 8px; }

    nav {
      display: flex;
      justify-content: center;
      gap: 24px;
      flex-wrap: wrap;
      background: #4a1023;
      padding: 14px;
    }

    nav a {
      color: white;
      text-decoration: none;
    }

    .hero {
      text-align: center;
      padding: 65px 20px;
      background: linear-gradient(135deg, #f6e4d1, #fff8ed);
    }

    .hero h2 { font-size: clamp(28px, 5vw, 46px); }
    .hero p { margin: 15px 0 24px; line-height: 1.7; }

    .btn {
      display: inline-block;
      padding: 12px 23px;
      border-radius: 5px;
      background: #8b1e3f;
      color: white;
      text-decoration: none;
      border: none;
      cursor: pointer;
      font-size: 15px;
    }

    section { padding: 45px 6%; }

    .section-title {
      text-align: center;
      font-size: 30px;
      margin-bottom: 30px;
    }

    .categories, .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
    }

    .category {
      background: #f3e2d5;
      padding: 25px 15px;
      text-align: center;
      border-radius: 8px;
    }

    .product {
      background: white;
      border: 1px solid #ead9cb;
      border-radius: 9px;
      overflow: hidden;
      box-shadow: 0 4px 14px #40132912;
      padding-bottom: 20px;
    }

    .product img {
      width: 100%;
      height: 290px;
      object-fit: cover;
      background: #f3e2d5;
    }

    .product h3, .product p { margin: 12px 15px; }
    .price { color: #8b1e3f; font-weight: bold; font-size: 19px; }
    .product .btn { margin-left: 15px; }

    .about {
      text-align: center;
      background: #f4e6d9;
      line-height: 1.9;
    }

    .contact {
      text-align: center;
      line-height: 2;
    }

    footer {
      background: #4a1023;
      color: white;
      text-align: center;
      padding: 22px;
    }

    @media (max-width: 480px) {
      section { padding: 35px 5%; }
      .product img { height: 250px; }
    }
  </style>
</head>
<body>

<header>
  <h1>✦ Kalyanamastu Collections ✦</h1>
  <p>Elegance Woven in Tradition</p>
</header>

<nav>
  <a href="#home">Home</a>
  <a href="#collections">Collections</a>
  <a href="#products">Sarees</a>
  <a href="#about">About Us</a>
  <a href="#contact">Contact</a>
</nav>

<section class="hero" id="home">
  <h2>Celebrate Every Occasion in Style</h2>
  <p>Discover beautiful sarees for weddings, festivals and
     every special moment in your life.</p>
  <a class="btn" href="#products">Explore Our Sarees</a>
</section>

<section id="collections">
  <h2 class="section-title">Our Collections</h2>
  <div class="categories">
    <div class="category">
      <h3>👑 Bridal Sarees</h3>
      <p>Make your special day unforgettable.</p>
    </div>
    <div class="category">
      <h3>✨ Silk Sarees</h3>
      <p>Timeless elegance and rich tradition.</p>
    </div>
    <div class="category">
      <h3>🌸 Fancy Sarees</h3>
      <p>Beautiful styles for every occasion.</p>
    </div>
  </div>
</section>

<section id="products">
  <h2 class="section-title">Featured Sarees</h2>
  <div class="products">

    <article class="product">
      <img src="https://placehold.co/500x600/8b1e3f/ffffff?text=Bridal+Silk+Saree"
           alt="Bridal silk saree">
      <h3>Bridal Silk Saree</h3>
      <p>Traditional bridal elegance.</p>
      <p class="price">₹4,999</p>
      <button class="btn" onclick="order('Bridal Silk Saree', 4999)">
        Order on WhatsApp
      </button>
    </article>

    <article class="product">
      <img src="https://placehold.co/500x600/bb873c/ffffff?text=Kanchipuram+Saree"
           alt="Kanchipuram saree">
      <h3>Kanchipuram Saree</h3>
      <p>Rich colors with elegant borders.</p>
      <p class="price">₹3,499</p>
      <button class="btn" onclick="order('Kanchipuram Saree', 3499)">
        Order on WhatsApp
      </button>
    </article>

    <article class="product">
      <img src="https://placehold.co/500x600/47735c/ffffff?text=Designer+Saree"
           alt="Designer saree">
      <h3>Designer Saree</h3>
      <p>A graceful look for every celebration.</p>
      <p class="price">₹1,999</p>
      <button class="btn" onclick="order('Designer Saree', 1999)">
        Order on WhatsApp
      </button>
    </article>

  </div>
</section>

<section class="about" id="about">
  <h2 class="section-title">About Our Store</h2>
  <p>
    Welcome to Kalyanamastu Collections, your destination for
    beautiful traditional and modern sarees. We bring together
    timeless Indian craftsmanship, elegant designs and styles
    for weddings, festivals and everyday celebrations.
  </p>
</section>

<section class="contact" id="contact">
  <h2 class="section-title">Contact Us</h2>
  <p>Shop: Kalyanamastu Collections</p>
  <p>Phone: Add your mobile number</p>
  <p>Address: Add your shop address</p>
  <a class="btn" href="#" onclick="contactShop(event)">
    Chat With Us on WhatsApp
  </a>
</section>

<footer>
  <p>© 2026 Kalyanamastu Collections</p>
  <p>Made with ♥ for saree lovers</p>
</footer>

<script>
  // Replace with your WhatsApp number, including country code.
  // Example for India: 919492775589
  const whatsappNumber = "919492775589";

  function order(name, price) {
    const message =
      `Hello Kalyanamastu Collections! I am interested in ${name}, priced at ₹${price}. Please share more details.`;

    const url =
      `https://wa.me/${whatsappNumber}?text=${encodeURIComponent(message)}`;

    window.open(url, "_blank");
  }

  function contactShop(event) {
    event.preventDefault();
    const message = encodeURIComponent(
      "Hello Kalyanamastu Collections! I would like to know more about your sarees."
    );
    window.open(
      `https://wa.me/${whatsappNumber}?text=${message}`,
      "_blank"
    );
  }
</script>

</body>
</html>
