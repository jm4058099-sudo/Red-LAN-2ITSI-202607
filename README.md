# Red-LAN-2ITSI-202607
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Manual Técnico - Red LAN 2ITSI</title>
    <style>
        :root {
            --primary: #1a4d80;
            --secondary: #2c3e50;
            --accent: #d4af37;
            --bg: #f8f9fa;
        }
        body { font-family: 'Segoe UI', Tahoma, sans-serif; margin: 0; display: flex; background: var(--bg); }
        
        /* Navegación Lateral */
        .sidebar { width: 260px; background: var(--secondary); height: 100vh; position: fixed; color: white; padding: 20px; overflow-y: auto; }
        .sidebar h2 { font-size: 1.2rem; color: var(--accent); border-bottom: 2px solid var(--accent); padding-bottom: 10px; }
        .sidebar a { display: block; color: #ddd; text-decoration: none; padding: 10px; border-radius: 5px; transition: 0.3s; }
        .sidebar a:hover { background: var(--primary); color: white; }

        /* Contenido */
        .main { margin-left: 300px; padding: 40px; width: 100%; max-width: 900px; }
        section { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 6px rgba(0,0,0,0.05); margin-bottom: 30px; }
        h1, h2 { color: var(--primary); }
        
        /* Tablas Técnicas */
        table { width: 100%; border-collapse: collapse; margin: 20px 0; }
        th { background: var(--primary); color: white; padding: 12px; text-align: left; }
        td { padding: 10px; border-bottom: 1px solid #eee; }
        
        /* Estilo de Código/Terminal */
        .terminal { background: #282c34; color: #abb2bf; padding: 15px; border-radius: 5px; font-family: monospace; }
        .badge { background: var(--accent); color: white; padding: 3px 8px; border-radius: 4px; font-size: 0.8rem; }
    </style>
</head>
<body>

    <nav class="sidebar">
        <h2>RED LAN 2ITSI</h2>
        <a href="#intro">Introducción</a>
        <a href="#roles">Roles y Equipo</a>
        <a href="#hard-soft">Hardware y Software</a>
        <a href="#config">Configuración IP</a>
        <a href="#colaboracion">Entorno Colaborativo</a>
        <a href="#pruebas">Pruebas y Resultados</a>
        <a href="#glosario">Glosario</a>
    </nav>

    <div class="main">
        <header style="text-align: center; margin-bottom: 50px;">
            <p>COMPLEJO EDUCATIVO CATOLICO DOCTORA MARIA JULIA HERNANDEZ</p>
            <h1>PROYECTO DE REDES LAN: INFRAESTRUCTURA</h1>
            <p>Simulación de Entorno Laboral - Redes Informáticas</p>
        </header>

        <section id="intro">
            <h2>Introducción</h2>
            <p>Este proyecto detalla la planificación y ejecución de una red LAN funcional con topología en estrella, operando bajo el segmento 192.168.10.0/24[cite: 11, 13]. Se busca replicar un ecosistema digital productivo con administración centralizada y alta disponibilidad[cite: 17, 18].</p>
        </section>

        <section id="roles">
            <h2>Roles Profesionales</h2>
            <table>
                <tr><th>Integrante</th><th>Rol</th><th>Dirección IP</th></tr>
                <tr><td>Gabriel Lara</td><td>Administrador de Red</td><td>192.168.10.10</td></tr>
                <tr><td>Abigail Navarro</td><td>Desarrollador Jr.</td><td>192.168.10.11</td></tr>
                <tr><td>Jose Miranda</td><td>Soporte y Gestor</td><td>192.168.10.12/14</td></tr>
                <tr><td>Celina Chavez</td><td>Analista de Red</td><td>192.168.10.13</td></tr>
            </table>
            <p><i>Responsabilidades basadas en la estructura organizacional del equipo[cite: 20].</i></p>
        </section>

        <section id="hard-soft">
            <h2>Hardware y Software</h2>
            <h3>Infraestructura Central</h3>
            <ul>
                <li><strong>Switch:</strong> TP-Link SG108 Gigabit (Nodo Central)[cite: 30, 31].</li>
                <li><strong>Cableado:</strong> UTP Categoría 6 bajo norma T568B[cite: 34, 39].</li>
            </ul>
            <h3>Software Aplicativo</h3>
            <ul>
                <li><strong>Servidor:</strong> Windows Server 2019[cite: 48].</li>
                <li><strong>Administración:</strong> Veyon para control remoto[cite: 55, 139].</li>
                <li><strong>Mensajería:</strong> LAN Messenger (Protocolo UDP/Broadcast)[cite: 59, 99].</li>
            </ul>
        </section>

        <section id="config">
            <h2>Configuración Lógica (IP Estática)</h2>
            <p>Para garantizar una administración estable, se configuró un direccionamiento de IP estática[cite: 77]:</p>
            <div class="terminal">
                Segmento de Red: 192.168.10.0/24 [cite: 13]<br>
                Máscara de Subred: 255.255.255.0 [cite: 79]<br>
                Puerta de Enlace: 192.168.1.1 [cite: 80]
            </div>
        </section>

        <section id="colaboracion">
            <h2>Entorno Colaborativo</h2>
            <p>Se implementó un repositorio central mediante el protocolo <strong>SMB (Server Message Block)</strong> en la ruta: <code>\\SERVER-LAN01\PUBLICO</code>[cite: 116, 117].</p>
            <p>La gestión de tareas se realizó mediante metodología <strong>Kanban</strong> en plataformas como ASANA, dividiendo el trabajo en Backlog, In Progress, Review y Done[cite: 63, 107, 109].</p>
        </section>

        <section id="pruebas">
            <h2>Pruebas y Resultados</h2>
            <ul>
                <li><strong>Prueba de Ping:</strong> Latencia < 1ms y 0% de pérdida de paquetes[cite: 122].</li>
                <li><strong>Transferencia SMB:</strong> Velocidad constante sin interrupciones[cite: 125].</li>
                <li><strong>Mensajería LAN:</strong> Recepción instantánea mediante broadcast local[cite: 128].</li>
            </ul>
        </section>

        <section id="glosario">
            <h2>Glosario Técnico</h2>
            <p><span class="badge">LAN</span> Red de área reducida (ej. aula 2ITSI)[cite: 130].</p>
            <p><span class="badge">Hostname</span> Nombre único que identifica a la PC (ej. SERVER-LAN01)[cite: 133].</p>
            <p><span class="badge">Crimpado</span> Proceso físico de unir el conector RJ-45 al cable[cite: 141].</p>
            <p><span class="badge">Full Duplex</span> Capacidad de transmitir y recibir datos simultáneamente[cite: 144].</p>
        </section>
    </div>
</body>
</html>
