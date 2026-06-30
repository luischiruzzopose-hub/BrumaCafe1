<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="Bruma Café & Brunch en Montevideo. Café de especialidad, brunch, pastelería artesanal y reservas de mesa." />
  <title>Bruma Café & Brunch | Montevideo</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="header">
    <nav class="nav">
      <a class="brand" href="#inicio"><img src="assets/logo.jpg" alt="Logo Bruma Café" /><span>Bruma Café</span></a>
      <button class="menu-btn" aria-label="Abrir menú">☰</button>
      <div class="nav-links">
        <a href="#inicio">Inicio</a><a href="#historia">Historia</a><a href="#menu">Menú</a><a href="#galeria">Galería</a><a href="#reservas">Reservas</a><a href="#contacto">Contacto</a>
      </div>
    </nav>
  </header>

  <main>
    <section id="inicio" class="hero">
      <div class="hero-overlay"></div>
      <div class="hero-content reveal">
        <p class="eyebrow">Entre sabores y pausa</p>
        <h1>Bruma Café & Brunch</h1>
        <p>Un rincón cálido en Montevideo para disfrutar café de especialidad, brunch artesanal y momentos tranquilos.</p>
        <div class="hero-buttons">
          <a href="#menu" class="btn primary">Ver menú</a>
          <a href="#reservas" class="btn secondary">Reservar mesa</a>
        </div>
      </div>
    </section>

    <section id="historia" class="section story">
      <div class="story-text reveal">
        <p class="eyebrow">Nuestra esencia</p>
        <h2>Café, brunch y calma en cada detalle</h2>
        <p>Bruma Café nace como un espacio pensado para bajar el ritmo. Combinamos café de calidad, pastelería fresca y desayunos abundantes en un ambiente moderno, cálido y cercano.</p>
        <div class="stats">
          <div><strong>+20</strong><span>opciones de menú</span></div>
          <div><strong>100%</strong><span>artesanal</span></div>
          <div><strong>UY</strong><span>Montevideo</span></div>
        </div>
      </div>
      <div class="story-img reveal"><img src="assets/fachada.jpg" alt="Fachada de Bruma Café" /></div>
    </section>

    <section id="menu" class="section menu-section">
      <div class="section-title reveal">
        <p class="eyebrow">Sabores destacados</p><h2>Menú de la casa</h2><p>Opciones pensadas para desayunar, merendar o disfrutar un buen brunch.</p>
      </div>
      <div class="menu-grid">
        <article class="menu-card reveal"><span>☕</span><h3>Cappuccino Bruma</h3><p>Café espresso, leche cremosa y arte latte.</p><strong>$180</strong></article>
        <article class="menu-card reveal"><span>🥐</span><h3>Croissant clásico</h3><p>Hojaldre artesanal, manteca y toque dorado.</p><strong>$160</strong></article>
        <article class="menu-card reveal"><span>🍳</span><h3>Brunch completo</h3><p>Huevos, tostadas, frutas, café y jugo natural.</p><strong>$490</strong></article>
        <article class="menu-card reveal"><span>🍰</span><h3>Torta del día</h3><p>Porción fresca de pastelería casera.</p><strong>$220</strong></article>
        <article class="menu-card reveal"><span>🥪</span><h3>Sándwich gourmet</h3><p>Pan artesanal, queso, vegetales y proteína a elección.</p><strong>$330</strong></article>
        <article class="menu-card reveal"><span>🫖</span><h3>Té de especialidad</h3><p>Selección de blends suaves y aromáticos.</p><strong>$170</strong></article>
      </div>
    </section>

    <section id="galeria" class="section gallery-section">
      <div class="section-title reveal"><p class="eyebrow">Nuestro espacio</p><h2>Galería</h2></div>
      <div class="gallery">
        <img class="reveal" src="assets/hero.jpg" alt="Café y croissant" />
        <img class="reveal" src="assets/fachada.jpg" alt="Entrada de cafetería" />
        <img class="reveal" src="assets/interior1.jpg" alt="Interior cafetería" />
        <img class="reveal" src="assets/interior2.jpg" alt="Salón Bruma Café" />
      </div>
    </section>

    <section id="reservas" class="section reservation">
      <div class="reservation-card reveal">
        <div>
          <p class="eyebrow">Reservas</p><h2>Reservá tu mesa</h2><p>Elegí día, hora y cantidad de personas. No requiere pago previo.</p>
        </div>
        <form class="booking-form">
          <input type="text" placeholder="Nombre" required>
          <input type="tel" placeholder="Teléfono / WhatsApp" required>
          <input type="date" required>
          <input type="time" required>
          <select required><option value="">Personas</option><option>1 persona</option><option>2 personas</option><option>3 personas</option><option>4 personas</option><option>5 o más</option></select>
          <button type="submit" class="btn primary">Enviar reserva</button>
          <p class="form-msg"></p>
        </form>
      </div>
    </section>

    <section id="contacto" class="section contact">
      <div class="contact-info reveal">
        <p class="eyebrow">Contacto</p><h2>Visitá Bruma Café</h2>
        <p><strong>Ubicación:</strong> Montevideo, Uruguay</p>
        <p><strong>Instagram:</strong> @brumacafe</p>
        <p><strong>Horario:</strong> Lunes a domingo · 9:00 a 20:00</p>
        <a class="btn secondary" href="https://wa.me/59899366787" target="_blank">Escribir por WhatsApp</a>
      </div>
      <iframe class="map reveal" src="https://www.google.com/maps?q=Montevideo%20Uruguay&output=embed" loading="lazy" title="Mapa Montevideo"></iframe>
    </section>
  </main>

  <a class="whatsapp" href="https://wa.me/59899366787" target="_blank" aria-label="WhatsApp">✆</a>
  <footer><p>© 2026 Bruma Café & Brunch · Sitio demo creado por LC Web Studio</p></footer>
  <script src="script.js"></script>
</body>
</html>
