<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Organizador Gráfico - Obras Especiales</title>
    <!-- Google Fonts & Font Awesome -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #f0f4fa 0%, #e6edf4 100%);
            font-family: 'Inter', sans-serif;
            padding: 2rem 1.5rem;
            color: #1a2c3e;
        }

        .container {
            max-width: 1400px;
            margin: 0 auto;
        }

        /* Título principal */
        .main-title {
            text-align: center;
            margin-bottom: 2.5rem;
        }
        .main-title h1 {
            font-size: 2.2rem;
            font-weight: 700;
            background: linear-gradient(135deg, #1e466e, #2b6a9f);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            letter-spacing: -0.5px;
        }
        .main-title p {
            font-size: 1rem;
            color: #4a627a;
            margin-top: 0.5rem;
            font-weight: 400;
        }

        /* Grid de procesos principales */
        .process-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 1.5rem;
            margin-bottom: 3rem;
        }

        .process-card {
            background: white;
            border-radius: 28px;
            padding: 1.5rem 1rem;
            text-align: center;
            box-shadow: 0 12px 24px -10px rgba(0, 0, 0, 0.1);
            transition: all 0.25s ease;
            cursor: pointer;
            border: 1px solid rgba(255,255,255,0.5);
            backdrop-filter: blur(2px);
        }
        .process-card:hover {
            transform: translateY(-6px);
            box-shadow: 0 22px 30px -12px rgba(0, 0, 0, 0.2);
        }
        .process-icon {
            font-size: 2.6rem;
            margin-bottom: 0.8rem;
        }
        .process-card h3 {
            font-size: 1.3rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
        }
        .process-card p {
            font-size: 0.85rem;
            color: #5d6f83;
            font-weight: 400;
        }

        /* colores personalizados por tarjeta */
        .card-1 { border-top: 5px solid #2c7da0; }
        .card-2 { border-top: 5px solid #2a9d8f; }
        .card-3 { border-top: 5px solid #e9c46a; }
        .card-4 { border-top: 5px solid #9c89b8; }

        /* Sección detallada del ejemplo (Muelle) */
        .example-section {
            background: white;
            border-radius: 32px;
            box-shadow: 0 20px 35px -12px rgba(0, 0, 0, 0.15);
            overflow: hidden;
            margin-top: 1rem;
            transition: all 0.3s;
        }
        .example-header {
            background: linear-gradient(120deg, #1f6392, #134b6b);
            padding: 1.5rem 2rem;
            color: white;
        }
        .example-header h2 {
            font-size: 1.7rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 12px;
        }
        .example-header h2 i {
            font-size: 2rem;
        }
        .example-header p {
            opacity: 0.9;
            margin-top: 6px;
            font-weight: 400;
        }
        .example-content {
            padding: 2rem;
        }
        .detail-block {
            margin-bottom: 2rem;
            border-left: 4px solid #e67e22;
            padding-left: 1.2rem;
            background: #fefaf5;
            border-radius: 16px;
            padding: 1rem 1.5rem;
        }
        .detail-block h3 {
            font-size: 1.3rem;
            font-weight: 600;
            color: #1e466e;
            margin-bottom: 1rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .badge-container {
            display: flex;
            flex-wrap: wrap;
            gap: 0.7rem;
            margin-top: 0.5rem;
        }
        .badge {
            background: white;
            border-radius: 40px;
            padding: 0.45rem 1rem;
            font-size: 0.85rem;
            font-weight: 500;
            box-shadow: 0 1px 3px rgba(0,0,0,0.05);
            border: 1px solid #e2e8f0;
            display: inline-flex;
            align-items: center;
            gap: 8px;
        }
        .badge i {
            color: #e67e22;
            font-size: 0.9rem;
        }
        .step-list {
            display: flex;
            flex-wrap: wrap;
            gap: 0.8rem;
            margin-top: 0.5rem;
        }
        .step-item {
            background: #eef2fa;
            border-radius: 40px;
            padding: 0.4rem 1.1rem;
            font-size: 0.85rem;
            font-weight: 500;
            color: #1f6392;
        }
        hr {
            margin: 1.2rem 0;
            border: 0;
            height: 1px;
            background: linear-gradient(to right, #ccc, transparent);
        }
        .footer-note {
            text-align: center;
            font-size: 0.75rem;
            color: #6c7e97;
            margin-top: 2rem;
            border-top: 1px solid #dce5ef;
            padding-top: 1.5rem;
        }
        @media (max-width: 680px) {
            body { padding: 1rem; }
            .example-header h2 { font-size: 1.3rem; }
            .example-content { padding: 1.2rem; }
        }
        .highlight {
            animation: pulse 0.5s ease;
        }
        @keyframes pulse {
            0% { transform: scale(1); background: #ffecb3; }
            100% { transform: scale(1); background: white; }
        }
        button.dummy {
            background: none;
            border: none;
        }
    </style>
</head>
<body>
<div class="container">
    <div class="main-title">
        <h1><i class="fas fa-hard-hat"></i> Procesos constructivos · Obras especiales</h1>
        <p>4 procesos fundamentales vistos en clase | Ejemplo detallado: construcción de un muelle sobre pilotes</p>
    </div>

    <!-- Los 4 procesos principales (cards) -->
    <div class="process-grid" id="processGrid">
        <div class="process-card card-1" data-process="muelle">
            <div class="process-icon"><i class="fas fa-ship"></i></div>
            <h3>🏗️ Muelles</h3>
            <p>Plataformas marítimas / fluviales sobre pilotes, cajones o losas.</p>
        </div>
        <div class="process-card card-2" data-process="ferro">
            <div class="process-icon"><i class="fas fa-train"></i></div>
            <h3>🚆 Obras ferroviarias</h3>
            <p>Vías férreas, balasto, durmientes, sistemas de electrificación.</p>
        </div>
        <div class="process-card card-3" data-process="hidro">
            <div class="process-icon"><i class="fas fa-water"></i></div>
            <h3>💧 Centrales hidroeléctricas</h3>
            <p>Presa, casa de máquinas, túneles de presión, vertederos.</p>
        </div>
        <div class="process-card card-4" data-process="cimentacion">
            <div class="process-icon"><i class="fas fa-layer-group"></i></div>
            <h3>🏛️ Cimentaciones especiales</h3>
            <p>Pilotes de gran diámetro, pantallas, losas postensadas.</p>
        </div>
    </div>

    <!-- Sección desplegada: Muelle (por defecto visible, pero podemos permitir cambiar con JS) -->
    <div class="example-section" id="detailSection">
        <div class="example-header">
            <h2><i class="fas fa-anchor"></i> Ejemplo en profundidad: MUELLE (plataforma sobre pilotes)</h2>
            <p>Proceso constructivo paso a paso, mano de obra, equipos y herramientas esenciales</p>
        </div>
        <div class="example-content">
            <!-- PROCESO CONSTRUCTIVO -->
            <div class="detail-block">
                <h3><i class="fas fa-clipboard-list"></i> 1. Proceso constructivo</h3>
                <div class="step-list">
                    <span class="step-item">🔍 Estudios previos (batimetría, suelo marino)</span>
                    <span class="step-item">📌 Replanteo y preparación del sitio</span>
                    <span class="step-item">🔨 Hincado de pilotes (martillo hidráulico / vibro)</span>
                    <span class="step-item">🧱 Construcción de cabezales y vigas de amarre</span>
                    <span class="step-item">🏗️ Colocación de losa prefabricada / loseta de compresión</span>
                    <span class="step-item">⚙️ Instalación de defensas, bolardos, pasarelas</span>
                    <span class="step-item">🧹 Acabados, curado y protección anticorrosiva</span>
                </div>
            </div>

            <!-- MANO DE OBRA -->
            <div class="detail-block">
                <h3><i class="fas fa-users"></i> 2. Mano de obra calificada</h3>
                <div class="badge-container">
                    <span class="badge"><i class="fas fa-user-tie"></i> Ing. residente</span>
                    <span class="badge"><i class="fas fa-draw-polygon"></i> Topógrafo</span>
                    <span class="badge"><i class="fas fa-crane"></i> Operador grúa flotante</span>
                    <span class="badge"><i class="fas fa-hammer"></i> Operador martillo hidráulico</span>
                    <span class="badge"><i class="fas fa-wrench"></i> Soldador estructural</span>
                    <span class="badge"><i class="fas fa-ruler-combined"></i> Fierrero</span>
                    <span class="badge"><i class="fas fa-cube"></i> Carpintero de encofrado</span>
                    <span class="badge"><i class="fas fa-trowel"></i> Albañil / concreto</span>
                    <span class="badge"><i class="fas fa-swimmer"></i> Buzo industrial</span>
                    <span class="badge"><i class="fas fa-hard-hat"></i> Personal de seguridad</span>
                </div>
            </div>

            <!-- EQUIPOS PRINCIPALES -->
            <div class="detail-block">
                <h3><i class="fas fa-tractor"></i> 3. Equipos</h3>
                <div class="badge-container">
                    <span class="badge"><i class="fas fa-ship"></i> Grúa sobre barcaza</span>
                    <span class="badge"><i class="fas fa-bolt"></i> Martillo hidráulico</span>
                    <span class="badge"><i class="fas fa-vibrator"></i> Vibrohincador</span>
                    <span class="badge"><i class="fas fa-truck"></i> Barcaza de transporte</span>
                    <span class="badge"><i class="fas fa-pump-water"></i> Bomba de concreto</span>
                    <span class="badge"><i class="fas fa-compress"></i> Compresor de aire</span>
                    <span class="badge"><i class="fas fa-charging-station"></i> Generador eléctrico</span>
                    <span class="badge"><i class="fas fa-sailboat"></i> Embarcaciones auxiliares</span>
                </div>
            </div>

            <!-- HERRAMIENTAS -->
            <div class="detail-block">
                <h3><i class="fas fa-tools"></i> 4. Herramientas de trabajo</h3>
                <div class="badge-container">
                    <span class="badge"><i class="fas fa-level-up-alt"></i> Nivel láser / Estación total</span>
                    <span class="badge"><i class="fas fa-tape"></i> Cintas métricas, plomadas</span>
                    <span class="badge"><i class="fas fa-vibrator"></i> Vibrador de concreto</span>
                    <span class="badge"><i class="fas fa-border-all"></i> Encofrados metálicos</span>
                    <span class="badge"><i class="fas fa-gavel"></i> Martillos, combas, cinceles</span>
                    <span class="badge"><i class="fas fa-welding"></i> Equipo de soldadura</span>
                    <span class="badge"><i class="fas fa-helmet-safety"></i> EPP: chaleco salvavidas, casco, arnés, guantes</span>
                </div>
            </div>
            <hr>
            <div style="font-size: 0.85rem; color: #2c5a7a; background:#eef2fa; border-radius: 20px; padding: 0.8rem 1rem;">
                <i class="fas fa-info-circle"></i> <strong>Semejanzas y diferencias:</strong> Tanto excavación como relleno son procesos complementarios. En un muelle, se requiere excavación submarina (dragado) y relleno de protección contra la socavación. La comprensión de estos procesos permite seleccionar correctamente equipos y métodos.
            </div>
        </div>
    </div>
    <div class="footer-note">
        <i class="fas fa-chalkboard-teacher"></i> Logro: Identificar diferencias entre excavación y relleno, y los procesos constructivos según proyecto | Elaborado para el foro y trabajo de obras especiales
    </div>
</div>

<!-- Interactividad opcional: resaltar tarjeta al hacer clic (solo efectos visuales) -->
<script>
    // Añade un pequeño efecto de animación al hacer clic en cualquier proceso
    const cards = document.querySelectorAll('.process-card');
    cards.forEach(card => {
        card.addEventListener('click', function() {
            // Remover highlight previo
            cards.forEach(c => c.classList.remove('highlight'));
            this.classList.add('highlight');
            // Podríamos cambiar el contenido de ejemplo dinámicamente, pero se mantiene el muelle por consistencia.
            // Solo mostramos un tooltip visual (ya que el ejemplo es del muelle)
            const processName = this.querySelector('h3').innerText;
            // Pequeño feedback en consola o podrías cambiar el título del ejemplo si quisieras.
            // Por requisito, dejamos fijo el muelle como ejemplo desarrollado.
            console.log(`Proceso seleccionado: ${processName} - El ejemplo desarrollado es Muelle.`);
            // Opcional: mostrar un mensaje sutil
            const header = document.querySelector('.example-header h2');
            header.style.transition = '0.2s';
            header.style.opacity = '0.7';
            setTimeout(() => { header.style.opacity = '1'; }, 150);
        });
    });
    // Animación inicial leve
    setTimeout(() => {
        const firstCard = document.querySelector('.process-card');
        if(firstCard) firstCard.classList.add('highlight');
        setTimeout(() => firstCard.classList.remove('highlight'), 800);
    }, 200);
</script>
</body>
</html> 
