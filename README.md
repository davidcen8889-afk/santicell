# santicell
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SANTI CELL - Soporte Técnico Profesional</title>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@300;400;600;800&display=swap" rel="stylesheet">
    <style>
        :root {
            --azul-deep: #001d3d;
            --azul-vibrante: #003566;
            --amarillo-oro: #ffc300;
            --whatsapp: #25d366;
            --bg: #f8f9fa;
        }

        body {
            font-family: 'Montserrat', sans-serif;
            margin: 0;
            background-color: var(--bg);
            color: #1a1a1a;
            scroll-behavior: smooth;
        }

        /* HEADER PROFESIONAL */
        header {
            background: linear-gradient(135deg, var(--azul-deep), var(--azul-vibrante));
            color: white;
            padding: 80px 20px 60px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);
        }

        header h1 { margin: 0; font-size: 3.8rem; font-weight: 800; letter-spacing: -2px; }

        /* PANEL DE CALIDAD GARANTIZADA */
        .panel-garantia {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin-top: -40px;
            padding: 0 20px;
            max-width: 1100px;
            margin-left: auto;
            margin-right: auto;
        }

        .card-garantia {
            background: white;
            padding: 25px;
            border-radius: 20px;
            text-align: center;
            box-shadow: 0 10px 25px rgba(0,0,0,0.1);
            border-bottom: 5px solid var(--amarillo-oro);
            transition: 0.3s;
        }

        .card-garantia:hover { transform: translateY(-10px); }
        .card-garantia .icon { font-size: 2.5rem; margin-bottom: 10px; display: block; }
        .card-garantia h4 { margin: 10px 0 5px; color: var(--azul-deep); font-weight: 800; font-size: 0.9rem; text-transform: uppercase; }
        .card-garantia p { font-size: 0.8rem; color: #666; margin: 0; }

        /* BOTONES DE NAVEGACIÓN RÁPIDA (AÑADIDOS) */
        .nav-rapida {
            display: flex;
            justify-content: center;
            gap: 15px;
            margin: 30px auto 0;
            flex-wrap: wrap;
            max-width: 1100px;
        }

        .btn-nav {
            background: var(--azul-deep);
            color: white;
            padding: 12px 25px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 800;
            font-size: 0.8rem;
            text-transform: uppercase;
            transition: 0.3s;
            border: 2px solid transparent;
        }

        .btn-nav:hover {
            background: var(--amarillo-oro);
            color: var(--azul-deep);
            transform: scale(1.05);
        }

        main { max-width: 1100px; margin: 60px auto; padding: 0 20px; }

        .seccion-premium {
            background: white; padding: 50px; border-radius: 40px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.05); margin-bottom: 50px;
        }

        h2 { text-align: center; font-weight: 800; font-size: 2.2rem; color: var(--azul-deep); }
        h2::after { content: ''; width: 50px; height: 5px; background: var(--amarillo-oro); display: block; margin: 15px auto; border-radius: 10px; }

        /* SERVICIOS */
        .servicios-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 30px; }
        .card-servicio { border-radius: 25px; overflow: hidden; border: 1px solid #eee; transition: 0.4s; text-align: center; background: #fff; }
        .card-servicio:hover { box-shadow: 0 20px 40px rgba(0,0,0,0.1); }
        .card-servicio img { width: 100%; height: 250px; object-fit: cover; cursor: pointer; }
        .card-servicio h3 { padding: 20px; margin: 0; color: var(--azul-deep); }

        /* TABLA DE PRECIOS */
        .tabla-precios { width: 100%; border-collapse: collapse; margin-top: 30px; border-radius: 15px; overflow: hidden; }
        .tabla-precios th { background: var(--azul-deep); color: white; padding: 20px; text-align: left; }
        .tabla-precios td { padding: 20px; border-bottom: 1px solid #f0f0f0; font-weight: 600; }
        tr:target { background-color: #fff9c4; border-left: 10px solid var(--amarillo-oro); transition: 0.5s; }

        /* ESTRELLAS Y COMENTARIOS */
        .stars-selector { font-size: 2.5rem; display: flex; justify-content: center; gap: 10px; margin-bottom: 20px; }
        .star-option { cursor: pointer; color: #ddd; transition: 0.2s; }
        .star-option.active { color: var(--amarillo-oro); }

        .comentario-real { background: #f1f4f8; padding: 25px; border-radius: 20px; margin-bottom: 15px; border-left: 6px solid var(--azul-vibrante); }
        .comentario-real strong { display: block; margin-bottom: 5px; }

        .form-input { width: 100%; padding: 15px; margin-bottom: 15px; border: 2px solid #eee; border-radius: 12px; font-family: inherit; box-sizing: border-box; }
        .btn-publicar { background: var(--azul-deep); color: white; border: none; padding: 15px; border-radius: 12px; width: 100%; font-weight: 800; cursor: pointer; transition: 0.3s; }
        .btn-publicar:hover { background: var(--amarillo-oro); color: var(--azul-deep); }

        /* BOTÓN WHATSAPP FLOTANTE (NUEVO) */
        .btn-ws-float {
            position: fixed; bottom: 30px; right: 30px; background-color: var(--whatsapp);
            color: white; width: 60px; height: 60px; border-radius: 50%;
            display: flex; justify-content: center; align-items: center; font-size: 30px;
            text-decoration: none; box-shadow: 0 10px 25px rgba(0,0,0,0.3); z-index: 9999;
        }

        footer { background: #000; color: white; text-align: center; padding: 60px 20px; }
        
        /* CONTENEDOR DE MAPA MÁS CHICO */
        .mapa-chico { 
            max-width: 500px; 
            height: 300px; 
            margin: 20px auto; 
            border-radius: 20px; 
            overflow: hidden;
            border: 2px solid var(--azul-vibrante);
        }
        .mapa-chico iframe { width: 100%; height: 100%; border: none; }
    </style>
</head>
<body id="inicio">

    <a href="https://wa.me/595976934684" class="btn-ws-float" target="_blank">📲</a>

    <header>
        <h1>SANTI CELL</h1>
        <p style="font-weight: 300; letter-spacing: 2px;">TECNOLOGÍA Y PRECISIÓN</p>
    </header>

    <div class="panel-garantia">
        <div class="card-garantia">
            <span class="icon">🛡️</span>
            <h4>Calidad Garantizada</h4>
            <p>Repuestos certificados AAA para mayor durabilidad.</p>
        </div>
        <div class="card-garantia">
            <span class="icon">⚡</span>
            <h4>Servicio Express</h4>
            <p>Reparaciones en el día. Tu tiempo es nuestra prioridad.</p>
        </div>
        <div class="card-garantia">
            <span class="icon">📋</span>
            <h4>Garantía Escrita</h4>
            <p>Todas nuestras reparaciones tienen respaldo legal.</p>
        </div>
        <div class="card-garantia">
            <span class="icon">👨‍🔧</span>
            <h4>Soporte Técnico</h4>
            <p>Técnicos especializados en micro-soldadura.</p>
        </div>
    </div>

    <div class="nav-rapida">
        <a href="#precios" class="btn-nav">Ver Presupuestos</a>
        <a href="#opiniones" class="btn-nav">Opiniones</a>
        <a href="#contacto" class="btn-nav">Ubicación (Mapa)</a>
    </div>

    <main>
        <section id="servicios" class="seccion-premium">
            <h2>Nuestros Servicios</h2>
            <div class="servicios-grid">
                <article class="card-servicio">
                    <a href="#fila-pantalla"><img src="IMG/images (4).jpg" alt="Pantalla"></a>
                    <h3>Cambio de Pantallas</h3>
                </article>
                <article class="card-servicio">
                    <a href="#fila-bateria"><img src="IMG/images (3).jpg" alt="Batería"></a>
                    <h3>Nuevas Baterías</h3>
                </article>
                <article class="card-servicio">
                    <a href="#fila-pin"><img src="IMG/images (2).jpg" alt="Pin"></a>
                    <h3>Pines de Carga</h3>
                </article>
            </div>
        </section>

        <section id="precios" class="seccion-premium">
            <h2>Presupuestos</h2>
            <table class="tabla-precios">
                <thead>
                    <tr><th>Servicio Técnico</th><th>Costo Aproximado</th></tr>
                </thead>
                <tbody>
                    <tr id="fila-pantalla"><td>Pantalla Completa</td><td>Desde ₲ 100.000</td></tr>
                    <tr id="fila-bateria"><td>Batería Alta Capacidad</td><td>Desde ₲ 80.000</td></tr>
                    <tr id="fila-pin"><td>Reparación Pin de Carga</td><td>Desde ₲ 50.000</td></tr>
                </tbody>
            </table>
        </section>

        <section id="opiniones" class="seccion-premium">
            <h2>Opiniones de la Comunidad</h2>
            <div id="lista-comentarios"></div>

            <div style="background: #fafafa; padding: 30px; border-radius: 20px; margin-top: 40px; text-align: center;">
                <h3>Calificá nuestro trabajo</h3>
                <div class="stars-selector">
                    <span class="star-option" data-v="1">★</span>
                    <span class="star-option" data-v="2">★</span>
                    <span class="star-option" data-v="3">★</span>
                    <span class="star-option" data-v="4">★</span>
                    <span class="star-option" data-v="5">★</span>
                </div>
                <input type="text" id="nombre" class="form-input" placeholder="Tu Nombre">
                <textarea id="mensaje" class="form-input" rows="3" placeholder="Tu opinión es muy importante..."></textarea>
                <button class="btn-publicar" onclick="publicar()">Publicar Comentario</button>
            </div>
        </section>
    </main>

    <footer id="contacto">
        <h2>SANTI CELL</h2>
        <p>📍 Itá, Central - Paraguay</p>
        
        <div class="mapa-chico">
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d14418.003463137974!2d-57.3551061!3d-25.3880529!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x945da588f016d91d%3A0x6a297779f4c330b6!2zSXTDoSwgUGFyYWd1YXk!5e0!3m2!1ses!2spy!4v1700000000000!5m2!1ses!2spy" allowfullscreen="" loading="lazy"></iframe>
        </div>

        <p style="margin-top: 40px; opacity: 0.3;">© 2026 Soporte Profesional.</p>
        <a href="#inicio" style="color: var(--amarillo-oro); text-decoration: none; font-size: 0.8rem;">↑ Volver arriba</a>
    </footer>

    <script>
        let rating = 0;
        const stars = document.querySelectorAll('.star-option');

        stars.forEach(s => {
            s.addEventListener('click', () => {
                rating = s.getAttribute('data-v');
                stars.forEach(st => {
                    st.classList.remove('active');
                    if(st.getAttribute('data-v') <= rating) st.classList.add('active');
                });
            });
        });

        function publicar() {
            const n = document.getElementById('nombre').value;
            const m = document.getElementById('mensaje').value;
            if(!n || !m || rating == 0) return alert("Completá todos los campos.");

            const lista = document.getElementById('lista-comentarios');
            const div = document.createElement('div');
            div.className = 'comentario-real';
            let s = ""; for(let i=0; i<5; i++) s += i < rating ? "★" : "☆";

            div.innerHTML = `<span style="color:#ffc300">${s}</span><strong>${n}</strong><p>${m}</p>`;
            lista.prepend(div);
            
            document.getElementById('nombre').value = "";
            document.getElementById('mensaje').value = "";
            rating = 0;
            stars.forEach(st => st.classList.remove('active'));
        }
    </script>
</body>
</html>
