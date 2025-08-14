<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Matías Ascanio - Página Personal</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Segoe UI', sans-serif;
            background-color: #f5f7fa;
            color: #333;
        }
        header {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1522202176988-66273c2fd55f') no-repeat center/cover;
            color: white;
            text-align: center;
            padding: 100px 20px;
            animation: fadeIn 2s ease;
        }
        header h1 {
            font-size: 3em;
            margin-bottom: 10px;
        }
        header p {
            font-size: 1.3em;
            opacity: 0.9;
        }
        nav {
            display: flex;
            justify-content: center;
            background: white;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            padding: 15px 0;
            position: sticky;
            top: 0;
            z-index: 100;
        }
        nav a {
            color: #333;
            margin: 0 20px;
            text-decoration: none;
            font-weight: bold;
            transition: color 0.3s;
        }
        nav a:hover {
            color: #007BFF;
        }
        section {
            max-width: 1000px;
            margin: auto;
            padding: 60px 20px;
            animation: fadeInUp 1s ease;
        }
        section h2 {
            font-size: 2em;
            margin-bottom: 20px;
            color: #007BFF;
        }
        section p {
            line-height: 1.6;
            font-size: 1.1em;
        }
        .proyectos {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        .card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }
        .card img {
            width: 100%;
            display: block;
        }
        .card:hover {
            transform: scale(1.05);
        }
        footer {
            background: #007BFF;
            color: white;
            text-align: center;
            padding: 20px;
            font-size: 0.9em;
            margin-top: 40px;
        }
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        @keyframes fadeInUp {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body>

    <header>
        <h1>Matías Ascanio</h1>
        <p>Explorador de ideas • Creativo • Apasionado por la tecnología</p>
    </header>

    <nav>
        <a href="#sobre-mi">Sobre mí</a>
        <a href="#proyectos">Proyectos</a>
        <a href="#contacto">Contacto</a>
    </nav>

    <section id="sobre-mi">
        <h2>Sobre mí</h2>
        <p>Hola, soy Matías Ascanio. Me encanta combinar creatividad y tecnología para dar vida a nuevas ideas. 
           En mi tiempo libre me dedico a aprender, experimentar y compartir conocimientos.</p>
    </section>

    <section id="proyectos">
        <h2>Proyectos</h2>
        <div class="proyectos">
            <div class="card">
                <img src="https://images.unsplash.com/photo-1506765515384-028b60a970df" alt="Proyecto 1">
                <div style="padding: 15px;">
                    <h3>Proyecto 1</h3>
                    <p>Descripción breve de este proyecto innovador que combina arte y tecnología.</p>
                </div>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085" alt="Proyecto 2">
                <div style="padding: 15px;">
                    <h3>Proyecto 2</h3>
                    <p>Una herramienta digital pensada para mejorar la productividad y creatividad.</p>
                </div>
            </div>
            <div class="card">
                <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f" alt="Proyecto 3">
                <div style="padding: 15px;">
                    <h3>Proyecto 3</h3>
                    <p>Un espacio de experimentación y aprendizaje constante.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="contacto">
        <h2>Contacto</h2>
        <p>📩 Escríbeme a <b>matiasascanio1959@gmail.com</b> o conecta conmigo en redes sociales.</p>
    </section>

    <footer>
        © 2025 Matías Ascanio — Todos los derechos reservados
    </footer>

</body>
</html>
