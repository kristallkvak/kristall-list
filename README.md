[exported (1).html](https://github.com/user-attachments/files/23197583/exported.1.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Кристал Лист - Защищенный список</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            background: linear-gradient(135deg, #87CEEB 0%, #B0E2FF 50%, #E6F3FF 100%);
            color: #2c3e50;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }

        .snowflakes {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            z-index: 1;
        }

        .snowflake {
            position: absolute;
            top: -10px;
            color: #ffffff;
            font-size: 1em;
            text-shadow: 0 0 5px rgba(255,255,255,0.5);
            animation: fall linear infinite;
            opacity: 0.8;
        }

        @keyframes fall {
            to {
                transform: translateY(100vh) rotate(360deg);
                opacity: 0;
            }
        }

        .container {
            position: relative;
            z-index: 2;
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
            text-align: center;
        }

        .header {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(15px);
            border-radius: 25px;
            padding: 40px;
            margin-bottom: 30px;
            box-shadow: 0 15px 35px rgba(135, 206, 235, 0.3);
            border: 2px solid rgba(255, 255, 255, 0.6);
        }

        .crystal-icon {
            font-size: 4em;
            margin-bottom: 20px;
            animation: float 3s ease-in-out infinite;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-10px); }
        }

        h1 {
            font-size: 2.8em;
            margin-bottom: 15px;
            background: linear-gradient(45deg, #2980b9, #3498db);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.1);
        }

        .subtitle {
            font-size: 1.4em;
            margin-bottom: 25px;
            color: #34495e;
            font-weight: bold;
        }

        .protection-badge {
            display: inline-block;
            background: linear-gradient(45deg, #27ae60, #2ecc71);
            color: white;
            padding: 10px 25px;
            border-radius: 50px;
            font-size: 1.1em;
            font-weight: bold;
            margin-bottom: 30px;
            box-shadow: 0 5px 15px rgba(39, 174, 96, 0.3);
        }

        .members-section {
            background: rgba(255, 255, 255, 0.85);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 35px;
            margin-bottom: 30px;
            box-shadow: 0 10px 30px rgba(135, 206, 235, 0.2);
            border: 2px solid rgba(255, 255, 255, 0.5);
        }

        .section-title {
            font-size: 2em;
            margin-bottom: 25px;
            color: #2980b9;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }

        .members-list {
            list-style: none;
            text-align: left;
            max-width: 400px;
            margin: 0 auto;
        }

        .member-item {
            background: linear-gradient(45deg, #f8f9fa, #e9ecef);
            margin-bottom: 15px;
            padding: 18px 25px;
            border-radius: 15px;
            font-size: 1.2em;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            border-left: 5px solid #3498db;
            transition: transform 0.3s ease;
        }

        .member-item:hover {
            transform: translateX(10px);
            background: linear-gradient(45deg, #e9ecef, #dee2e6);
        }

        .member-username {
            color: #2980b9;
            text-decoration: none;
        }

        .member-username:hover {
            color: #1c5985;
            text-decoration: underline;
        }

        .channel-link {
            display: inline-block;
            background: linear-gradient(45deg, #3498db, #2980b9);
            color: white;
            text-decoration: none;
            padding: 18px 35px;
            border-radius: 50px;
            font-size: 1.3em;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 8px 25px rgba(52, 152, 219, 0.4);
            border: 2px solid rgba(255, 255, 255, 0.5);
            margin-top: 20px;
        }

        .channel-link:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(52, 152, 219, 0.6);
            background: linear-gradient(45deg, #2980b9, #3498db);
        }

        .footer {
            margin-top: 40px;
            color: #7f8c8d;
            font-size: 0.9em;
            opacity: 0.8;
        }

        @media (max-width: 768px) {
            .container {
                padding: 20px 15px;
            }
            
            .header, .members-section {
                padding: 25px 20px;
            }
            
            h1 {
                font-size: 2.2em;
            }
            
            .section-title {
                font-size: 1.6em;
            }
            
            .member-item {
                font-size: 1.1em;
                padding: 15px 20px;
            }
        }
    </style>
</head>
<body>
    <div class="snowflakes" id="snowflakes"></div>
    
    <div class="container">
        <div class="header">
            <div class="crystal-icon">🔮</div>
            <h1>Кристал Лист</h1>
            <div class="subtitle">Привет, это лист от Кристала</div>
            <div class="protection-badge">🛡 Под защитой листа</div>
            <p style="font-size: 1.2em; line-height: 1.6; color: #2c3e50;">
                Все кто есть в этом листе являются под защитой этого листа.<br>
                Я - кристальный @strongfz
            </p>
        </div>

        <div class="members-section">
            <h2 class="section-title">Участники листа</h2>
            <ul class="members-list">
                <li class="member-item">
                    1. <a href="https://t.me/strongfz" class="member-username" target="_blank">@strongfz</a>
                </li>
                <li class="member-item">
                    2. <a href="https://t.me/attackmiyarnovv" class="member-username" target="_blank">@attackmiyarnovv</a>
                </li>
            </ul>
        </div>

        <div class="members-section">
            <h2 class="section-title">Мой канал</h2>
            <p style="font-size: 1.2em; margin-bottom: 20px; color: #2c3e50;">
                А также ссылка на мой канал ниже!
            </p>
            <a href="https://t.me/+K3N3c2-Q45wyMDFi" class="channel-link" target="_blank">
                📢 Перейти в Telegram канал
            </a>
        </div>

        <div class="footer">
            🔮 Кристал Лист · Защита и безопасность
        </div>
    </div>

    <script>
        // Создание снежинок
        function createSnowflakes() {
            const snowflakesContainer = document.getElementById('snowflakes');
            const snowflakeCount = 60;
            
            for (let i = 0; i < snowflakeCount; i++) {
                const snowflake = document.createElement('div');
                snowflake.className = 'snowflake';
                snowflake.innerHTML = '❄';
                
                // Случайные параметры для снежинок
                const size = Math.random() * 1.2 + 0.5;
                const left = Math.random() * 100;
                const animationDuration = Math.random() * 12 + 8;
                const animationDelay = Math.random() * 5;
                const opacity = Math.random() * 0.7 + 0.3;
                
                snowflake.style.left = left + 'vw';
                snowflake.style.fontSize = size + 'em';
                snowflake.style.animationDuration = animationDuration + 's';
                snowflake.style.animationDelay = animationDelay + 's';
                snowflake.style.opacity = opacity;
                
                snowflakesContainer.appendChild(snowflake);
            }
        }

        // Запуск при загрузке страницы
        document.addEventListener('DOMContentLoaded', createSnowflakes);
    </script>
</body>
</html>
