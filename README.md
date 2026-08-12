<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Marco Signorini | Chef Privado & Experiencias Gastronómicas</title>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg-color: #0f0f0f;
            --surface-color: #181818;
            --accent-gold: #d4af37;
            --text-main: #f0f0f0;
            --text-muted: #a0a0a0;
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body {
            font-family: 'Montserrat', sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            line-height: 1.6;
        }

        h1, h2, h3, .serif { font-family: 'Cormorant Garamond', serif; }

        header {
            min-height: 85vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 2rem;
            background: linear-gradient(rgba(15, 15, 15, 0.75), rgba(15, 15, 15, 1)), 
                        url('https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=1200&q=80') center/cover no-repeat;
        }

        header h1 { font-size: 3.5rem; color: var(--accent-gold); letter-spacing: 2px; }
        header p { font-size: 1.2rem; color: var(--text-muted); margin-top: 10px; max-width: 600px; }
        
        .btn-whatsapp {
            display: inline-block;
            margin-top: 2rem;
            padding: 0.9rem 2rem;
            background-color: var(--accent-gold);
            color: #000;
            font-weight: 600;
            text-decoration: none;
            border-radius: 4px;
            transition: 0.3s;
        }
        .btn-whatsapp:hover { background-color: #f1c40f; transform: translateY(-2px); }

        section { padding: 4rem 1.5rem; max-width: 1000px; margin: 0 auto; }
        h2 { font-size: 2.5rem; color: var(--accent-gold); text-align: center; margin-bottom: 2rem; }

        .about { text-align: center; max-width: 750px; margin: 0 auto; }
        .about p { font-size: 1.05rem; color: #ccc; margin-bottom: 1rem; }

        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 1.5rem; }
        
        .card {
            background-color: var(--surface-color);
            padding: 2rem;
            border-radius: 6px;
            border: 1px solid #282828;
            transition: 0.3s;
        }
        .card:hover { border-color: var(--accent-gold); }
        .card h3 { font-size: 1.8rem; color: var(--accent-gold); margin-bottom: 0.5rem; }
        .card p { color: var(--text-muted); font-size: 0.95rem; }

        .gallery img {
            width: 100%;
            height: 220px;
            object-fit: cover;
            border-radius: 6px;
        }

        footer {
            text-align: center;
            padding: 2rem;
            border-top: 1px solid #222;
            color: var(--text-muted);
            font-size: 0.85rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Marco Signorini</h1>
        <p class="serif" style="font-size: 1.5rem; font-style: italic;">Chef Ejecutivo & Especialidades Gastronómicas</p>
        <p>Experiencias culinarias exclusivas, cenas privadas y eventos a medida.</p>
        <!-- Reemplaza el 00000000000 con tu número de WhatsApp incluyendo código de país (ej. 18091234567) -->
        <a href="https://wa.me/00000000000?text=Hola%20Chef%20Marco,%20me%20gustaría%20solicitar%20información%20sobre%20sus%20servicios" class="btn-whatsapp" target="_blank">Reservar Experiencia</a>
    </header>

    <section class="about">
        <h2>Sobre Mí</h2>
        <p>Con una sólida trayectoria en cocina de especialidades y dirección gastronómica, mi objetivo es transformar cualquier ocasión en una experiencia culinaria inolvidable.</p>
        <p>Desde cenas privadas íntimas y menús degustación de alta cocina, hasta talleres gastronómicos interactivos (pasta fresca, salsas artesanales y repostería). Cada detalle está diseñado con rigor, ingredientes de alta calidad y técnicas refinadas.</p>
    </section>

    <section>
        <h2>Servicios Exclusivos</h2>
        <div class="grid">
            <div class="card">
                <h3>Cenas Privadas & Degustación</h3>
                <p>Diseño e interpretación de menús personalizados de varios pasos directamente en la comodidad de su residencia o villa.</p>
            </div>
            <div class="card">
                <h3>Eventos Culinarios & Catering</h3>
                <p>Atención gastronómica integral para celebraciones especiales, reuniones corporativas y banquetes privados con alto nivel de detalle.</p>
            </div>
            <div class="card">
                <h3>Clases Privadas & Workshops</h3>
                <p>Talleres interactivos e instruccionales sobre elaboración de pastas frescas artesanales, salsas tradicionales y alta repostería.</p>
            </div>
        </div>
    </section>

    <section>
        <h2>Galería</h2>
        <div class="grid gallery">
            <img src="https://images.unsplash.com/photo-1551218808-94e220e084d2?auto=format&fit=crop&w=600&q=80" alt="Plato gourmet">
            <img src="https://images.unsplash.com/photo-1556910103-1c02745aae4d?auto=format&fit=crop&w=600&q=80" alt="Pasta fresca elaborada a mano">
            <img src="https://images.unsplash.com/photo-1544025162-d76694265947?auto=format&fit=crop&w=600&q=80" alt="Cena privada">
        </div>
    </section>

    <footer>
        <p>© 2026 Marco Signorini - Todos los derechos reservados.</p>
    </footer>

</body>
</html>
