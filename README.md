<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>¿Eres la botsita? 🤖✨</title>
    <style>
        /* Fondo animado con degradado */
        body {
            font-family: 'Comic Sans MS', 'Arial', sans-serif;
            background: linear-gradient(-45deg, #ff9a9e, #fecfef, #a1c4fd, #c2e9fb);
            background-size: 400% 400%;
            animation: gradientBG 15s ease infinite;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            perspective: 1000px;
        }

        @keyframes gradientBG {
            0% { background-position: 0% 50%; }
            50% { background-position: 100% 50%; }
            100% { background-position: 0% 50%; }
        }

        /* Tarjeta principal interactiva */
        .contenedor {
            text-align: center;
            background-color: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            padding: 50px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(214, 51, 132, 0.3);
            border: 4px dashed #ff69b4;
            transform: rotate(-1deg);
            transition: all 0.5s ease;
            max-width: 450px;
            z-index: 10;
        }

        .contenedor:hover {
            transform: rotate(0deg) scale(1.02);
        }

        h1 {
            color: #ff1493;
            font-size: 2.2rem;
            text-shadow: 2px 2px #fff, 4px 4px #ffb6c1;
            margin-bottom: 30px;
            animation: bounce 2s infinite;
            line-height: 1.3;
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        /* Contenedor de botones */
        .botones {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 20px;
        }

        /* Estilo base de los botones */
        button {
            padding: 15px 35px;
            font-size: 1.3rem;
            font-weight: bold;
            border: none;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 8px 15px rgba(0,0,0,0.1);
        }

        /* Botón SÍ */
        #btnSi {
            background: linear-gradient(135deg, #00ff87 0%, #60efff 100%);
            color: #111;
            transition: transform 0.2s, box-shadow 0.2s;
        }

        #btnSi:hover {
            transform: scale(1.2) rotate(5deg);
            box-shadow: 0 0 25px #00ff87;
        }

        /* Botón NO: Rebelde */
        #btnNo {
            background: linear-gradient(135deg, #ff416c 0%, #ff4b2b 100%);
            color: white;
            position: fixed; 
            z-index: 999;
            transition: all 0.1s ease-out;
            box-shadow: 0 5px 15px rgba(255, 65, 108, 0.4);
        }

        /* Emojis graciosos al final */
        .celebracion {
            display: none;
            font-size: 5rem;
            animation: float 2s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(0deg); }
            50% { transform: translateY(-15px) rotate(10deg); }
        }
    </style>
</head>
<body>

    <div class="contenedor" id="tarjeta">
        <h1 id="pregunta">Oye... ¿tú eres la botsita? 🤖💞</h1>
        <div class="celebracion" id="fiesta">🙄🤦‍♂️💨</div>
        <div class="botones">
            <button id="btnSi" onclick="aceptar()">¡SÍ! 💕</button>
            <button id="btnNo" style="top: 55%; left: 52%;">Nop 😜</button>
        </div>
    </div>

    <script>
        const btnNo = document.getElementById('btnNo');
        const btnSi = document.getElementById('btnSi');
        const pregunta = document.getElementById('pregunta');
        const fiesta = document.getElementById('fiesta');
        const tarjeta = document.getElementById('tarjeta');

        // Función para mover el botón "No" por toda la pantalla
        function esquivarBotón() {
            const anchoVentana = window.innerWidth;
            const altoVentana = window.innerHeight;

            const xMax = anchoVentana - btnNo.offsetWidth;
            const yMax = altoVentana - btnNo.offsetHeight;

            const randomX = Math.floor(Math.random() * xMax);
            const randomY = Math.floor(Math.random() * yMax);

            btnNo.style.left = randomX + 'px';
            btnNo.style.top = randomY + 'px';
        }

        btnNo.addEventListener('mouseover', esquivarBotón);
        btnNo.addEventListener('touchstart', function(e) {
            e.preventDefault(); 
            esquivarBotón();
        });

        // El nuevo mensaje resignado al dar clic en "SÍ"
        function aceptar() {
            pregunta.innerHTML = "Bueno, ya sabía que eras una botsita... pero eres mi botsita, pus ya qué. 🙄😮‍💨";
            fiesta.style.display = "block";
            btnNo.style.display = 'none'; // Desaparece el botón "No"
            
            // Cambios de estilo para el final cómico
            tarjeta.style.border = "4px solid #ff1493";
            tarjeta.style.transform = "scale(1.05)";
            btnSi.style.display = 'none'; // Ocultamos el botón para que solo quede el texto y el emoji
        }
    </script>

</body>
</html>
