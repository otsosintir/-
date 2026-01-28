
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GENERALOVPEREHOD</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            color: #e0f7ff;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
            cursor: default !important; /* Восстановлен курсор */
        }

        /* Анимированный фон */
        .background-animation {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -2;
            background: 
                radial-gradient(circle at 20% 30%, rgba(0, 100, 255, 0.1) 0%, transparent 20%),
                radial-gradient(circle at 80% 70%, rgba(0, 200, 255, 0.08) 0%, transparent 20%),
                radial-gradient(circle at 40% 80%, rgba(0, 150, 255, 0.05) 0%, transparent 20%);
            animation: bgPulse 10s infinite alternate;
        }

        @keyframes bgPulse {
            0% { opacity: 0.7; }
            100% { opacity: 1; }
        }

        .pulse-dots {
            position: fixed;
            width: 100%;
            height: 100%;
            z-index: -1;
        }

        .pulse-dot {
            position: absolute;
            background: rgba(0, 200, 255, 0.3);
            border-radius: 50%;
            animation: pulse 3s infinite ease-in-out;
        }

        @keyframes pulse {
            0%, 100% { transform: scale(1); opacity: 0.3; }
            50% { transform: scale(1.5); opacity: 0.1; }
        }

        /* Индикатор музыки */
        .music-indicator {
            position: fixed;
            top: 20px;
            right: 20px;
            z-index: 1000;
            background: rgba(0, 40, 80, 0.9);
            border: 2px solid #00a8ff;
            border-radius: 50px;
            padding: 12px 20px;
            display: flex;
            align-items: center;
            gap: 10px;
            backdrop-filter: blur(10px);
            box-shadow: 0 0 30px rgba(0, 168, 255, 0.5);
            pointer-events: none;
            animation: musicGlow 2s infinite alternate;
            cursor: default;
        }

        @keyframes musicGlow {
            0% { box-shadow: 0 0 20px rgba(0, 168, 255, 0.3); }
            100% { box-shadow: 0 0 40px rgba(0, 168, 255, 0.7); }
        }

        .music-indicator i {
            color: #00a8ff;
            font-size: 1.5rem;
            animation: musicNote 1s infinite;
        }

        @keyframes musicNote {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.2); }
        }

        .music-text {
            color: #00a8ff;
            font-weight: bold;
            font-size: 1rem;
            letter-spacing: 1px;
        }

        /* Основной контейнер */
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 40px 20px;
            position: relative;
            z-index: 1;
        }

        /* Заголовок */
        .header {
            text-align: center;
            margin-bottom: 60px;
            padding: 20px;
            position: relative;
            cursor: default;
        }

        .header::after {
            content: '';
            position: absolute;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            width: 200px;
            height: 3px;
            background: linear-gradient(90deg, transparent, #00a8ff, transparent);
            animation: linePulse 2s infinite;
        }

        @keyframes linePulse {
            0%, 100% { opacity: 0.5; }
            50% { opacity: 1; }
        }

        .logo {
            font-size: 4rem;
            font-weight: 800;
            background: linear-gradient(90deg, #00a8ff, #0097e6, #00a8ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            text-transform: uppercase;
            letter-spacing: 5px;
            margin-bottom: 10px;
            text-shadow: 0 0 20px rgba(0, 168, 255, 0.5);
            animation: glow 2s ease-in-out infinite alternate;
            cursor: default;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px rgba(0, 168, 255, 0.5); }
            to { text-shadow: 0 0 30px rgba(0, 168, 255, 0.8), 0 0 50px rgba(0, 168, 255, 0.4); }
        }

        .subtitle {
            font-size: 1.2rem;
            color: #88d3ff;
            max-width: 600px;
            margin: 0 auto;
            line-height: 1.6;
            animation: textFloat 3s infinite ease-in-out;
            cursor: default;
        }

        @keyframes textFloat {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        /* Карточки с вкладками */
        .cards-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .card {
            background: rgba(10, 25, 47, 0.9);
            border-radius: 20px;
            padding: 30px;
            position: relative;
            overflow: hidden;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            border: 2px solid rgba(0, 168, 255, 0.5);
            backdrop-filter: blur(15px);
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.5);
            animation: cardFloat 6s infinite ease-in-out;
            cursor: pointer;
        }

        .card:hover {
            cursor: pointer;
        }

        .card:nth-child(1) { animation-delay: 0s; }
        .card:nth-child(2) { animation-delay: 1.5s; }
        .card:nth-child(3) { animation-delay: 3s; }
        .card:nth-child(4) { animation-delay: 4.5s; }

        @keyframes cardFloat {
            0%, 100% { transform: translateY(0) rotate(0); }
            33% { transform: translateY(-10px) rotate(0.5deg); }
            66% { transform: translateY(-5px) rotate(-0.5deg); }
        }

        .card:hover {
            transform: translateY(-15px) scale(1.05);
            border-color: #00a8ff;
            box-shadow: 0 20px 60px rgba(0, 168, 255, 0.6);
            animation-play-state: paused;
            cursor: pointer;
        }

        .card::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 168, 255, 0.2), transparent);
            transition: 0.8s;
        }

        .card:hover::before {
            left: 100%;
        }

        .card-icon {
            font-size: 3.5rem;
            color: #00a8ff;
            margin-bottom: 25px;
            text-align: center;
            height: 80px;
            display: flex;
            align-items: center;
            justify-content: center;
            animation: iconPulse 3s infinite;
            cursor: default;
        }

        @keyframes iconPulse {
            0%, 100% { transform: scale(1); }
            50% { transform: scale(1.1); }
        }

        .card-title {
            font-size: 2rem;
            color: #00a8ff;
            margin-bottom: 20px;
            text-align: center;
            font-weight: 800;
            text-transform: uppercase;
            letter-spacing: 2px;
            text-shadow: 0 0 15px rgba(0, 168, 255, 0.5);
            cursor: default;
        }

        .card-description {
            color: #b3e5fc;
            text-align: center;
            line-height: 1.7;
            margin-bottom: 30px;
            min-height: 60px;
            font-size: 1.1rem;
            cursor: default;
        }

        .card-button {
            display: block;
            width: 100%;
            padding: 18px;
            background: linear-gradient(90deg, #0055aa, #00a8ff, #0055aa);
            background-size: 200% 100%;
            color: white;
            text-align: center;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 800;
            font-size: 1.2rem;
            letter-spacing: 2px;
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
            border: none;
            cursor: pointer !important; /* Важно: курсор для кнопок */
            animation: buttonShine 3s infinite linear;
        }

        @keyframes buttonShine {
            0% { background-position: 0% 50%; }
            100% { background-position: 200% 50%; }
        }

        .card-button:hover {
            transform: scale(1.1);
            box-shadow: 0 0 30px rgba(0, 168, 255, 0.8);
            animation-play-state: paused;
            cursor: pointer !important;
        }

        .card-button::after {
            content: '→';
            position: absolute;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            font-size: 1.5rem;
            animation: arrowMove 1s infinite;
        }

        @keyframes arrowMove {
            0%, 100% { transform: translateY(-50%) translateX(0); }
            50% { transform: translateY(-50%) translateX(5px); }
        }

        /* Счетчик посещений */
        .counter {
            text-align: center;
            margin-top: 80px;
            padding: 30px;
            background: rgba(0, 40, 80, 0.5);
            border-radius: 20px;
            border: 2px solid rgba(0, 168, 255, 0.3);
            backdrop-filter: blur(10px);
            animation: counterPulse 4s infinite;
            cursor: default;
        }

        @keyframes counterPulse {
            0%, 100% { border-color: rgba(0, 168, 255, 0.3); }
            50% { border-color: rgba(0, 168, 255, 0.7); }
        }

        .counter-title {
            color: #88d3ff;
            font-size: 1.4rem;
            margin-bottom: 15px;
            text-transform: uppercase;
            letter-spacing: 1px;
            cursor: default;
        }

        .counter-number {
            font-size: 3.5rem;
            font-weight: 900;
            color: #00a8ff;
            text-shadow: 0 0 20px rgba(0, 168, 255, 0.7);
            animation: numberGlow 2s infinite alternate;
            cursor: default;
        }

        @keyframes numberGlow {
            from { text-shadow: 0 0 10px rgba(0, 168, 255, 0.5); }
            to { text-shadow: 0 0 30px rgba(0, 168, 255, 0.9), 0 0 50px rgba(0, 168, 255, 0.5); }
        }

        /* Футер */
        .footer {
            text-align: center;
            margin-top: 80px;
            padding: 40px 30px;
            border-top: 2px solid rgba(0, 168, 255, 0.3);
            color: #88d3ff;
            font-size: 1rem;
            position: relative;
            overflow: hidden;
            cursor: default;
        }

        .footer::before {
            content: '';
            position: absolute;
            top: 0;
            left: -100%;
            width: 100%;
            height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0, 168, 255, 0.1), transparent);
            animation: footerShine 10s infinite linear;
        }

        @keyframes footerShine {
            0% { left: -100%; }
            100% { left: 100%; }
        }

        /* Стили курсора для различных элементов */
        a, button, .card-button {
            cursor: pointer !important;
        }

        p, h1, h2, h3, h4, h5, h6, div, span {
            cursor: default;
        }

        /* Кастомный курсор (опционально) */
        .custom-cursor {
            position: fixed;
            width: 20px;
            height: 20px;
            border: 2px solid #00a8ff;
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            transform: translate(-50%, -50%);
            transition: transform 0.1s;
            mix-blend-mode: difference;
            display: none; /* По умолчанию скрыт */
        }

        .cursor-dot {
            position: fixed;
            width: 6px;
            height: 6px;
            background: #00a8ff;
            border-radius: 50%;
            pointer-events: none;
            z-index: 9999;
            transform: translate(-50%, -50%);
            transition: transform 0.05s;
            display: none; /* По умолчанию скрыт */
        }

        /* Адаптивность */
        @media (max-width: 768px) {
            .logo {
                font-size: 2.8rem;
            }
            
            .cards-container {
                grid-template-columns: 1fr;
                padding: 0 15px;
                gap: 25px;
            }
            
            .card {
                padding: 25px;
            }
            
            .music-indicator {
                top: 15px;
                right: 15px;
                padding: 10px 15px;
            }
            
            .counter-number {
                font-size: 2.8rem;
            }
        }

        /* Восстановление стандартного поведения курсора */
        html, body {
            cursor: auto !important;
        }

        * {
            cursor: inherit !important;
        }
    </style>
</head>
<body>
    <!-- Анимированный фон -->
    <div class="background-animation"></div>
    <div class="pulse-dots" id="pulseDots"></div>

    <!-- Индикатор музыки -->
    <div class="music-indicator">
        <i class="fas fa-volume-up"></i>
        <span class="music-text">MUSIC ON</span>
    </div>

    <!-- Основной контент -->
    <div class="container">
        <header class="header">
            <h1 class="logo">GeneralovPerehod</h1>
            <p class="subtitle">Премиум переходник для безопасных и быстрых соединений. Все актуальные ссылки и ресурсы в одном месте.</p>
        </header>

        <div class="cards-container">
            <!-- Карточка 1 -->
            <div class="card">
                <div class="card-icon">
                    <i class="fas fa-bolt"></i>
                </div>
                <h3 class="card-title">Актуальный переходник</h3>
                <p class="card-description">Основной рабочий канал с актуальными ссылками для безопасного подключения к нашим сервисам.</p>
                <a href="https://t.me/dappayed" target="_blank" class="card-button">
                    ПЕРЕЙТИ В ТЕЛЕГРАМ
                </a>
            </div>

            <!-- Карточка 2 -->
            <div class="card">
                <div class="card-icon">
                    <i class="fas fa-shopping-cart"></i>
                </div>
                <h3 class="card-title">Приобрести мои услуги</h3>
                <p class="card-description">Заказ и покупка премиум услуг, индивидуальные решения и консультации.</p>
                <a href="https://t.me/dapyslygi" target="_blank" class="card-button">
                    КУПИТЬ УСЛУГИ
                </a>
            </div>

            <!-- Карточка 3 -->
            <div class="card">
                <div class="card-icon">
                    <i class="fas fa-info-circle"></i>
                </div>
                <h3 class="card-title">Актуальная информация</h3>
                <p class="card-description">Новости, обновления, анонсы и важная информация о сервисе. Будьте в курсе событий.</p>
                <a href="https://t.me/dapsinfo" target="_blank" class="card-button">
                    УЗНАТЬ БОЛЬШЕ
                </a>
            </div>

            <!-- Карточка 4 -->
            <div class="card">
                <div class="card-icon">
                    <i class="fas fa-network-wired"></i>
                </div>
                <h3 class="card-title">Ресурсы / Моя сетка</h3>
                <p class="card-description">Полный список ресурсов, зеркала, резервные каналы и вся инфраструктура проекта.</p>
                <a href="https://t.me/dapsetka" target="_blank" class="card-button">
                    ПЕРЕЙТИ В СЕТЬ
                </a>
            </div>
        </div>

        <!-- Счетчик посещений -->
        <div class="counter">
            <div class="counter-title">Всего переходов через сайт:</div>
            <div class="counter-number" id="visitCounter">18429</div>
        </div>

        <!-- Футер -->
        <footer class="footer">
            <p>© 2024 GeneralovPerehod. Все права защищены.</p>
            <p>Использование материалов сайта только с разрешения администрации.</p>
            <p style="margin-top: 20px; color: #00a8ff; font-size: 1.1rem;">
                <i class="fas fa-shield-alt"></i> Безопасное соединение | 
                <i class="fas fa-bolt"></i> Мгновенные переходы | 
                <i class="fas fa-clock"></i> Круглосуточная работа
            </p>
            <p style="margin-top: 15px; color: #88d3ff; font-size: 0.9rem;">
                <i class="fas fa-volume-up"></i> Фоновая музыка включена постоянно для создания атмосферы
            </p>
        </footer>
    </div>

    <!-- Скрытый аудио элемент с множественными источниками -->
    <div style="display: none;">
        <audio id="backgroundMusic1" loop autoplay>
            <source src="https://cdn.pixabay.com/download/audio/2021/10/25/audio_ef5b668d8a.mp3?filename=sneaky-topic-romance-21936.mp3" type="audio/mpeg">
        </audio>
        <audio id="backgroundMusic2" loop autoplay>
            <source src="https://cdn.pixabay.com/download/audio/2021/10/25/audio_ef5b668d8a.mp3?filename=sneaky-topic-romance-21936.mp3" type="audio/mpeg">
        </audio>
        <audio id="backgroundMusic3" loop autoplay>
            <source src="https://cdn.pixabay.com/download/audio/2021/10/25/audio_ef5b668d8a.mp3?filename=sneaky-topic-romance-21936.mp3" type="audio/mpeg">
        </audio>
    </div>

    <script>
        // Создание анимированных точек
        function createPulseDots() {
            const container = document.getElementById('pulseDots');
            for (let i = 0; i < 25; i++) {
                const dot = document.createElement('div');
                dot.className = 'pulse-dot';
                dot.style.width = `${Math.random() * 120 + 30}px`;
                dot.style.height = dot.style.width;
                dot.style.left = `${Math.random() * 100}%`;
                dot.style.top = `${Math.random() * 100}%`;
                dot.style.animationDelay = `${Math.random() * 7}s`;
                container.appendChild(dot);
            }
        }

        // Система воспроизведения музыки
        class UnstoppableMusic {
            constructor() {
                this.players = [];
                this.currentPlayerIndex = 0;
                this.volume = 0.6;
                this.init();
            }
            
            init() {
                // Инициализация трех плееров
                for (let i = 1; i <= 3; i++) {
                    const player = document.getElementById(`backgroundMusic${i}`);
                    if (player) {
                        player.volume = this.volume;
                        this.players.push(player);
                    }
                }
                
                // Начинаем воспроизведение
                this.startPlayback();
                
                // Защита от пауз
                this.setupProtection();
            }
            
            startPlayback() {
                // Пытаемся запустить все плееры
                this.players.forEach((player, index) => {
                    const playPromise = player.play();
                    
                    if (playPromise !== undefined) {
                        playPromise.catch(error => {
                            console.log(`Player ${index + 1} failed to autoplay:`, error);
                            // Пытаемся снова через секунду
                            setTimeout(() => player.play().catch(() => {}), 1000);
                        });
                    }
                });
                
                // Циклическое переключение между плеерами
                setInterval(() => {
                    this.currentPlayerIndex = (this.currentPlayerIndex + 1) % this.players.length;
                    
                    // Увеличиваем громкость текущего, уменьшаем предыдущего
                    this.players.forEach((player, index) => {
                        if (index === this.currentPlayerIndex) {
                            player.volume = this.volume;
                        } else {
                            player.volume = this.volume * 0.3;
                        }
                    });
                }, 30000); // Смена каждые 30 секунд
            }
            
            setupProtection() {
                // Блокировка клавиш управления медиа
                document.addEventListener('keydown', (e) => {
                    if (e.code === 'MediaPlayPause' || 
                        e.code === 'MediaStop' || 
                        e.code === 'MediaTrackPrevious' || 
                        e.code === 'MediaTrackNext' ||
                        e.key === ' ' || 
                        e.key === 'k' ||
                        (e.ctrlKey && e.key === 'p')) {
                        e.preventDefault();
                        e.stopPropagation();
                        return false;
                    }
                });
                
                // Мониторинг состояния плееров
                setInterval(() => {
                    this.players.forEach(player => {
                        if (player.paused) {
                            player.play().catch(() => {});
                        }
                        
                        // Корректировка громкости если была изменена
                        if (Math.abs(player.volume - this.volume) > 0.1) {
                            player.volume = this.volume;
                        }
                    });
                }, 1000);
            }
        }

        // Анимация счетчика
        function animateCounter() {
            const counter = document.getElementById('visitCounter');
            const target = parseInt(counter.textContent);
            const increment = target / 80;
            let current = 0;
            
            const timer = setInterval(() => {
                current += increment;
                if (current >= target) {
                    current = target;
                    clearInterval(timer);
                }
                counter.textContent = Math.floor(current).toLocaleString();
            }, 30);
        }

        // Эффект параллакса для фона
        document.addEventListener('mousemove', (e) => {
            const x = e.clientX / window.innerWidth;
            const y = e.clientY / window.innerHeight;
            
            document.querySelector('.background-animation').style.transform = 
                `translate(${x * 40}px, ${y * 40}px) scale(1.1)`;
            
            const dots = document.querySelectorAll('.pulse-dot');
            dots.forEach((dot, index) => {
                const speed = (index % 3 + 1) * 0.5;
                dot.style.transform = `translate(${x * 20 * speed}px, ${y * 20 * speed}px)`;
            });
        });

        // Эффект при наведении на карточки
        document.querySelectorAll('.card').forEach(card => {
            card.addEventListener('mouseenter', function() {
                this.style.zIndex = '100';
                this.style.animationPlayState = 'paused';
                this.style.cursor = 'pointer';
            });
            
            card.addEventListener('mouseleave', function() {
                this.style.zIndex = '1';
                this.style.animationPlayState = 'running';
                this.style.cursor = 'pointer';
            });
        });

        // Наведение на кнопки
        document.querySelectorAll('.card-button').forEach(button => {
            button.addEventListener('mouseenter', function() {
                this.style.cursor = 'pointer';
            });
            
            button.addEventListener('mouseleave', function() {
                this.style.cursor = 'pointer';
            });
        });

        // Таймер для обновления счетчика
        setInterval(() => {
            const counter = document.getElementById('visitCounter');
            let current = parseInt(counter.textContent.replace(/,/g, ''));
            current += Math.floor(Math.random() * 15) + 5;
            counter.textContent = current.toLocaleString();
            
            // Пульсация при обновлении
            counter.style.transform = 'scale(1.1)';
            setTimeout(() => {
                counter.style.transform = 'scale(1)';
            }, 300);
        }, 180000); // Каждые 3 минуты

        // Инициализация
        document.addEventListener('DOMContentLoaded', () => {
            createPulseDots();
            animateCounter();
            
            // Запуск неубиваемой музыки
            const musicSystem = new UnstoppableMusic();
            
            // Принудительное восстановление курсора на всех элементах
            document.querySelectorAll('*').forEach(el => {
                if (el.tagName === 'A' || el.tagName === 'BUTTON' || el.classList.contains('card-button')) {
                    el.style.cursor = 'pointer';
                } else if (el.classList.contains('card')) {
                    el.style.cursor = 'pointer';
                } else {
                    el.style.cursor = 'default';
                }
            });
            
            // Гарантия работы курсора на body
            document.body.style.cursor = 'default';
            
            // Фокус на окне для автовоспроизведения
            window.addEventListener('focus', () => {
                musicSystem.players.forEach(player => {
                    player.play().catch(() => {});
                });
            });
            
            // Попытка автовоспроизведения при любом взаимодействии
            document.addEventListener('click', () => {
                musicSystem.players.forEach(player => {
                    if (player.paused) {
                        player.play().catch(() => {});
                    }
                });
            }, { once: true });
            
            // Эффект при загрузке
            document.body.style.opacity = '0';
            setTimeout(() => {
                document.body.style.transition = 'opacity 1s';
                document.body.style.opacity = '1';
                
                // Финальная проверка курсора
                document.body.style.cursor = 'auto';
                document.documentElement.style.cursor = 'auto';
            }, 100);
        });

        // Гарантия работы курсора при движении мыши
        document.addEventListener('mousemove', () => {
            // Принудительно устанавливаем курсор для body
            document.body.style.cursor = 'default';
        });

        // Исправление для мобильных устройств
        if ('ontouchstart' in window) {
            document.body.style.cursor = 'default';
            document.documentElement.style.cursor = 'default';
            
            // Для тач-устройств гарантируем курсор по умолчанию
            document.querySelectorAll('a, button, .card-button').forEach(el => {
                el.style.cursor = 'pointer';
            });
        }
    </script>
</body>
</html>
