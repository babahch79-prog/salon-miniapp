[index.html](https://github.com/user-attachments/files/36873911/index.html)
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title># SALON</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
    <style>
        /* === БАЗОВЫЕ СТИЛИ === */
        * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
        
        body {
            background-color: #09090B;
            color: #FAFAFA;
            font-family: 'Inter', sans-serif;
            font-size: 15px;
            line-height: 1.5;
            overflow: hidden; /* Убираем скролл страницы */
        }

        .app-container {
            position: relative;
            width: 100vw;
            max-width: 430px;
            margin: 0 auto;
            height: 100vh;
        }

        .screen {
            position: absolute;
            top: 0; left: 0;
            width: 100%; height: 100%;
            padding: 24px 16px;
            display: flex;
            flex-direction: column;
            background-color: #09090B;
            opacity: 0;
            pointer-events: none;
            transform: translateX(100%); /* По умолчанию скрыты справа */
        }

        .screen.active {
            opacity: 1;
            pointer-events: auto;
            transform: translateX(0);
            transition: none;
        }

        /* === АНИМАЦИИ ПЕРЕХОДОВ === */
        /* ВНИЗ (Главный -> Мастера) */
        @keyframes slideInDown {
            0% { transform: translateY(-100%); filter: blur(2px); opacity: 0.7; }
            50% { transform: translateY(-20%); filter: blur(4px); }
            100% { transform: translateY(0); filter: blur(0px); opacity: 1; }
        }
        @keyframes slideOutUp {
            0% { transform: translateY(0); filter: blur(0px); opacity: 1; }
            50% { transform: translateY(20%); filter: blur(4px); }
            100% { transform: translateY(100%); filter: blur(2px); opacity: 0.7; }
        }

        /* ВПРАВО (Мастера -> Дата и т.д.) */
        @keyframes slideInRight {
            0% { transform: translateX(100%); filter: blur(2px); opacity: 0.7; }
            50% { transform: translateX(20%); filter: blur(4px); }
            100% { transform: translateX(0); filter: blur(0px); opacity: 1; }
        }
        @keyframes slideOutLeft {
            0% { transform: translateX(0); filter: blur(0px); opacity: 1; }
            50% { transform: translateX(-20%); filter: blur(4px); }
            100% { transform: translateX(-100%); filter: blur(2px); opacity: 0.7; }
        }

        /* НАЗАД (Влево / Вверх) */
        @keyframes slideInLeft {
            0% { transform: translateX(-100%); filter: blur(2px); opacity: 0.7; }
            50% { transform: translateX(-20%); filter: blur(4px); }
            100% { transform: translateX(0); filter: blur(0px); opacity: 1; }
        }
        @keyframes slideOutRight {
            0% { transform: translateX(0); filter: blur(0px); opacity: 1; }
            50% { transform: translateX(20%); filter: blur(4px); }
            100% { transform: translateX(100%); filter: blur(2px); opacity: 0.7; }
        }
        @keyframes slideInUp {
            0% { transform: translateY(100%); filter: blur(2px); opacity: 0.7; }
            50% { transform: translateY(20%); filter: blur(4px); }
            100% { transform: translateY(0); filter: blur(0px); opacity: 1; }
        }
        @keyframes slideOutDown {
            0% { transform: translateY(0); filter: blur(0px); opacity: 1; }
            50% { transform: translateY(-20%); filter: blur(4px); }
            100% { transform: translateY(-100%); filter: blur(2px); opacity: 0.7; }
        }

        /* Классы для запуска анимаций */
        .slide-in-down { animation: slideInDown 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; pointer-events: auto; }
        .slide-out-up { animation: slideOutUp 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        .slide-in-right { animation: slideInRight 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards; pointer-events: auto; }
        .slide-out-left { animation: slideOutLeft 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        .slide-in-left { animation: slideInLeft 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards; pointer-events: auto; }
        .slide-out-right { animation: slideOutRight 0.45s cubic-bezier(0.16, 1, 0.3, 1) forwards; }
        .slide-in-up { animation: slideInUp 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; pointer-events: auto; }
        .slide-out-down { animation: slideOutDown 0.5s cubic-bezier(0.16, 1, 0.3, 1) forwards; }

        /* === UI ЭЛЕМЕНТЫ === */
        .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 32px; }
        .logo-large { font-family: 'JetBrains Mono', monospace; font-size: 32px; font-weight: 700; letter-spacing: -1px; margin-bottom: 48px; }
        .logo { font-family: 'JetBrains Mono', monospace; font-size: 20px; font-weight: 500; letter-spacing: -0.5px; }
        
        .back-btn { color: #8B0000; text-decoration: none; font-size: 14px; font-weight: 500; cursor: pointer; display: flex; align-items: center; gap: 4px; }
        .back-btn:active { opacity: 0.7; }

        .hero-tag { font-family: 'JetBrains Mono', monospace; font-size: 11px; color: #8B0000; text-transform: uppercase; letter-spacing: 1px; margin-bottom: 16px; }
        .hero-title { font-size: 36px; font-weight: 700; letter-spacing: -1px; line-height: 1.1; margin-bottom: 16px; }
        .hero-title span { color: #8B0000; }
        .hero-subtitle { color: #A1A1AA; font-size: 15px; margin-bottom: 48px; }

        .title { font-size: 28px; font-weight: 600; letter-spacing: -0.8px; margin-bottom: 8px; }
        .subtitle { color: #A1A1AA; font-size: 14px; margin-bottom: 32px; }

        /* КНОПКИ */
        .actions { display: flex; flex-direction: column; gap: 12px; margin-bottom: 32px; }
        .action-btn {
            width: 100%; background-color: #8B0000; color: #FFFFFF; border: none; border-radius: 12px;
            padding: 18px; font-family: 'Inter', sans-serif; font-size: 15px; font-weight: 600;
            cursor: pointer; transition: opacity 0.2s; display: flex; justify-content: space-between; align-items: center;
        }
        .action-btn:active { opacity: 0.8; }
        .action-btn.secondary { background-color: #18181B; border: 1px solid #27272A; }
        .action-btn .arrow { font-size: 18px; }

        .bottom-action { margin-top: auto; padding-top: 24px; }
        .btn-primary {
            width: 100%; background-color: #8B0000; color: #FFFFFF; border: none; border-radius: 12px;
            padding: 16px; font-family: 'Inter', sans-serif; font-size: 15px; font-weight: 600;
            cursor: pointer; transition: opacity 0.2s;
        }
        .btn-primary:active { opacity: 0.8; }
        .btn-primary:disabled { background-color: #27272A; color: #52525B; cursor: not-allowed; }

        /* ФУТЕР */
        .footer-info { display: flex; justify-content: space-between; padding-top: 24px; border-top: 1px solid #27272A; }
        .footer-item { display: flex; flex-direction: column; gap: 4px; }
        .footer-label { font-family: 'JetBrains Mono', monospace; font-size: 10px; color: #52525B; text-transform: uppercase; letter-spacing: 0.5px; }
        .footer-value { font-size: 14px; font-weight: 500; }

        /* === КАРУСЕЛЬ МАСТЕРОВ === */
        .masters-carousel {
            flex: 1; display: flex; overflow-x: auto; scroll-snap-type: x mandatory;
            -webkit-overflow-scrolling: touch; scrollbar-width: none; padding: 0 8px;
        }
        .masters-carousel::-webkit-scrollbar { display: none; }

        .master-card {
            flex: 0 0 calc(100% - 16px); scroll-snap-align: center;
            background-color: #18181B; border: 1px solid #27272A; border-radius: 16px;
            overflow: hidden; cursor: pointer; transition: all 0.2s ease; margin: 0 8px; max-height: 100%;
        }
        .master-card:last-child { margin-right: 8px; }
        .master-card:active { transform: scale(0.98); }
        .master-card.selected { border-color: #8B0000; border-width: 2px; }

        .master-photo {
            width: 100%; height: 280px; background: linear-gradient(135deg, #27272A 0%, #18181B 100%);
            display: flex; align-items: center; justify-content: center; color: #52525B;
            font-family: 'JetBrains Mono', monospace; font-size: 14px; position: relative;
        }
        .master-photo::after {
            content: ''; position: absolute; bottom: 0; left: 0; right: 0; height: 80px;
            background: linear-gradient(to top, #18181B, transparent);
        }

        .master-info { padding: 12px 20px 20px; /* Убран подбородок */ }
        .master-name { font-size: 20px; font-weight: 600; margin-bottom: 6px; }
        .master-spec { color: #A1A1AA; font-size: 14px; margin-bottom: 12px; }
        .master-stats { display: flex; gap: 16px; font-family: 'JetBrains Mono', monospace; font-size: 12px; color: #71717A; }

        .master-check {
            position: absolute; top: 16px; right: 16px; width: 32px; height: 32px;
            background-color: #8B0000; border-radius: 50%; display: flex; align-items: center;
            justify-content: center; color: white; font-size: 16px; opacity: 0; transition: opacity 0.2s; z-index: 2;
        }
        .master-card.selected .master-check { opacity: 1; }

        /* ИНДИКАТОРЫ И СТРЕЛКИ */
        .carousel-controls { position: relative; margin-top: 16px; margin-bottom: 8px; min-height: 24px; }
        
        .carousel-indicators { display: flex; justify-content: center; gap: 8px; }
        .indicator {
            width: 8px; height: 8px; border-radius: 50%; background-color: #27272A;
            transition: all 0.3s ease; cursor: pointer;
        }
        .indicator:hover { background-color: #52525B; }
        .indicator.active { background-color: #8B0000; width: 24px; border-radius: 4px; }

        .carousel-arrows {
            display: none; justify-content: space-between; position: absolute;
            top: 50%; left: 0; right: 0; transform: translateY(-50%); pointer-events: none; z-index: 10;
        }
        @media (hover: hover) { .carousel-arrows { display: flex; } } /* Только для ПК */

        .arrow-btn {
            pointer-events: auto; width: 32px; height: 32px; border-radius: 50%;
            background-color: rgba(9, 9, 11, 0.8); border: 1px solid #27272A; color: #FAFAFA;
            font-size: 18px; cursor: pointer; display: flex; align-items: center; justify-content: center;
            transition: all 0.2s; backdrop-filter: blur(4px);
        }
        .arrow-btn:hover { background-color: #8B0000; border-color: #8B0000; }
        .arrow-btn:active { transform: scale(0.95); }

        /* СПИСКИ (Дата/Время) */
        .card-list { display: flex; flex-direction: column; gap: 12px; flex: 1; overflow-y: auto; }
        .card {
            background-color: #18181B; border: 1px solid #27272A; border-radius: 12px; padding: 16px;
            display: flex; justify-content: space-between; align-items: center; cursor: pointer; transition: all 0.2s ease;
        }
        .card:active { background-color: #27272A; transform: scale(0.98); }
        .card.selected { background-color: #1C1C1E; border-color: #8B0000; }
        .card-info { display: flex; flex-direction: column; gap: 4px; }
        .card-name { font-size: 16px; font-weight: 500; }
        .card-spec { color: #A1A1AA; font-size: 13px; }
        .card-check { color: #8B0000; font-size: 18px; opacity: 0; transition: opacity 0.2s; }
        .card.selected .card-check { opacity: 1; }

        .time-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; flex: 1; overflow-y: auto; }
        .time-slot {
            background-color: #18181B; border: 1px solid #27272A; border-radius: 8px; padding: 12px;
            text-align: center; font-family: 'JetBrains Mono', monospace; font-size: 14px;
            cursor: pointer; transition: all 0.2s ease;
        }
        .time-slot:active { background-color: #27272A; transform: scale(0.95); }
        .time-slot.selected { background-color: #8B0000; border-color: #8B0000; color: #FFFFFF; }

        /* ПОДТВЕРЖДЕНИЕ */
        .confirm-summary { background-color: #18181B; border: 1px solid #27272A; border-radius: 12px; padding: 20px; margin-bottom: 24px; }
        .confirm-row { display: flex; justify-content: space-between; padding: 12px 0; border-bottom: 1px solid #27272A; }
        .confirm-row:last-child { border-bottom: none; }
        .confirm-label { color: #A1A1AA; font-size: 14px; }
        .confirm-value { font-weight: 500; font-size: 14px; }
        .success-icon { font-size: 48px; text-align: center; margin-bottom: 16px; }
    </style>
</head>
<body>

    <div class="app-container">
        
        <!-- ЭКРАН 1: ГЛАВНЫЙ -->
        <div id="screen-home" class="screen active">
            <div class="logo-large"># SALON</div>
            <div class="hero-tag">Premium Barbershop</div>
            <h1 class="hero-title">Запись<br>без <span>ожидания</span></h1>
            <p class="hero-subtitle">Выберите мастера, время и приходите точно к назначенному часу.</p>

            <div class="actions">
                <button class="action-btn" onclick="goToScreen('screen-masters', 'down')">
                    <span>Записаться</span><span class="arrow">→</span>
                </button>
                <button class="action-btn secondary"><span>Мои записи</span><span class="arrow">→</span></button>
                <button class="action-btn secondary"><span>Связаться с салоном</span><span class="arrow">→</span></button>
            </div>

            <div class="footer-info">
                <div class="footer-item"><span class="footer-label">Адрес</span><span class="footer-value">Минск, ул. Примерная 1</span></div>
                <div class="footer-item"><span class="footer-label">Часы</span><span class="footer-value">10:00 — 22:00</span></div>
            </div>
        </div>

        <!-- ЭКРАН 2: МАСТЕРА (КАРУСЕЛЬ) -->
        <div id="screen-masters" class="screen">
            <div class="header">
                <a class="back-btn" onclick="goToScreen('screen-home', 'up')">← Назад</a>
                <div class="logo"># SALON</div>
                <div style="width: 40px;"></div>
            </div>

            <h1 class="title">Выберите мастера</h1>
            <p class="subtitle">Листайте вправо или используйте стрелки</p>

            <div class="masters-carousel" id="mastersCarousel">
                <div class="master-card" onclick="selectMaster(this, 'Алексей', 'Барбер • Топ-мастер')">
                    <div class="master-photo">ФОТО МАСТЕРА<div class="master-check">✓</div></div>
                    <div class="master-info">
                        <div class="master-name">Алексей</div>
                        <div class="master-spec">Барбер • Топ-мастер</div>
                        <div class="master-stats"><span>Опыт: 5 лет</span><span>Рейтинг: 4.9</span></div>
                    </div>
                </div>

                <div class="master-card" onclick="selectMaster(this, 'Мария', 'Колорист • Стилист')">
                    <div class="master-photo">ФОТО МАСТЕРА<div class="master-check">✓</div></div>
                    <div class="master-info">
                        <div class="master-name">Мария</div>
                        <div class="master-spec">Колорист • Стилист</div>
                        <div class="master-stats"><span>Опыт: 7 лет</span><span>Рейтинг: 5.0</span></div>
                    </div>
                </div>

                <div class="master-card" onclick="selectMaster(this, 'Дмитрий', 'Барбер • Универсал')">
                    <div class="master-photo">ФОТО МАСТЕРА<div class="master-check">✓</div></div>
                    <div class="master-info">
                        <div class="master-name">Дмитрий</div>
                        <div class="master-spec">Барбер • Универсал</div>
                        <div class="master-stats"><span>Опыт: 4 года</span><span>Рейтинг: 4.8</span></div>
                    </div>
                </div>
            </div>

            <!-- Управление каруселью -->
            <div class="carousel-controls">
                <div class="carousel-arrows">
                    <button class="arrow-btn" onclick="scrollCarousel(-1)">‹</button>
                    <button class="arrow-btn" onclick="scrollCarousel(1)">›</button>
                </div>
                <div class="carousel-indicators">
                    <div class="indicator active" onclick="goToSlide(0)"></div>
                    <div class="indicator" onclick="goToSlide(1)"></div>
                    <div class="indicator" onclick="goToSlide(2)"></div>
                </div>
            </div>

            <div class="bottom-action">
                <button class="btn-primary" id="btn-masters" onclick="goToScreen('screen-date', 'right')" disabled>Продолжить</button>
            </div>
        </div>

        <!-- ЭКРАН 3: ДАТА -->
        <div id="screen-date" class="screen">
            <div class="header">
                <a class="back-btn" onclick="goToScreen('screen-masters', 'left')">← Назад</a>
                <div class="logo"># SALON</div>
                <div style="width: 40px;"></div>
            </div>
            <h1 class="title">Выберите дату</h1>
            <p class="subtitle">Свободные окна на ближайшие 7 дней</p>

            <div class="card-list">
                <div class="card" onclick="selectDate(this, 'Сегодня', '16.12')"><div class="card-info"><span class="card-name">Сегодня</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">16.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Завтра', '17.12')"><div class="card-info"><span class="card-name">Завтра</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">17.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Четверг', '18.12')"><div class="card-info"><span class="card-name">Четверг</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">18.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Пятница', '19.12')"><div class="card-info"><span class="card-name">Пятница</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">19.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Суббота', '20.12')"><div class="card-info"><span class="card-name">Суббота</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">20.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Воскресенье', '21.12')"><div class="card-info"><span class="card-name">Воскресенье</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">21.12</span></div><span class="card-check">✓</span></div>
                <div class="card" onclick="selectDate(this, 'Понедельник', '22.12')"><div class="card-info"><span class="card-name">Понедельник</span><span class="card-spec" style="font-family: 'JetBrains Mono', monospace;">22.12</span></div><span class="card-check">✓</span></div>
            </div>
            <div class="bottom-action"><button class="btn-primary" id="btn-date" onclick="goToScreen('screen-time', 'right')" disabled>Продолжить</button></div>
        </div>

        <!-- ЭКРАН 4: ВРЕМЯ -->
        <div id="screen-time" class="screen">
            <div class="header">
                <a class="back-btn" onclick="goToScreen('screen-date', 'left')">← Назад</a>
                <div class="logo"># SALON</div>
                <div style="width: 40px;"></div>
            </div>
            <h1 class="title">Выберите время</h1>
            <p class="subtitle">Свободные слоты на выбранный день</p>

            <div class="time-grid">
                <div class="time-slot" onclick="selectTime(this, '10:00')">10:00</div>
                <div class="time-slot" onclick="selectTime(this, '11:00')">11:00</div>
                <div class="time-slot" onclick="selectTime(this, '12:00')">12:00</div>
                <div class="time-slot" onclick="selectTime(this, '13:00')">13:00</div>
                <div class="time-slot" onclick="selectTime(this, '14:00')">14:00</div>
                <div class="time-slot" onclick="selectTime(this, '15:00')">15:00</div>
                <div class="time-slot" onclick="selectTime(this, '16:00')">16:00</div>
                <div class="time-slot" onclick="selectTime(this, '17:00')">17:00</div>
                <div class="time-slot" onclick="selectTime(this, '18:00')">18:00</div>
                <div class="time-slot" onclick="selectTime(this, '19:00')">19:00</div>
                <div class="time-slot" onclick="selectTime(this, '20:00')">20:00</div>
                <div class="time-slot" onclick="selectTime(this, '21:00')">21:00</div>
            </div>
            <div class="bottom-action"><button class="btn-primary" id="btn-time" onclick="goToScreen('screen-confirm', 'right')" disabled>Продолжить</button></div>
        </div>

        <!-- ЭКРАН 5: ПОДТВЕРЖДЕНИЕ -->
        <div id="screen-confirm" class="screen">
            <div class="header">
                <a class="back-btn" onclick="goToScreen('screen-time', 'left')">← Назад</a>
                <div class="logo"># SALON</div>
                <div style="width: 40px;"></div>
            </div>
            <h1 class="title">Подтверждение</h1>
            <p class="subtitle">Проверьте данные записи</p>

            <div class="confirm-summary">
                <div class="confirm-row"><span class="confirm-label">Мастер</span><span class="confirm-value" id="confirm-master">—</span></div>
                <div class="confirm-row"><span class="confirm-label">Дата</span><span class="confirm-value" id="confirm-date">—</span></div>
                <div class="confirm-row"><span class="confirm-label">Время</span><span class="confirm-value" id="confirm-time">—</span></div>
                <div class="confirm-row"><span class="confirm-label">Услуга</span><span class="confirm-value">Стрижка</span></div>
                <div class="confirm-row"><span class="confirm-label">Стоимость</span><span class="confirm-value">30 BYN</span></div>
            </div>
            <div class="bottom-action"><button class="btn-primary" onclick="confirmBooking()">Подтвердить запись</button></div>
        </div>

        <!-- ЭКРАН 6: УСПЕХ -->
        <div id="screen-success" class="screen">
            <div class="header"><div style="width: 40px;"></div><div class="logo"># SALON</div><div style="width: 40px;"></div></div>
            <div class="hero" style="text-align: center; flex: 1; display: flex; flex-direction: column; justify-content: center;">
                <div class="success-icon">✓</div>
                <h1 class="title" style="text-align: center;">Запись подтверждена</h1>
                <p class="subtitle" style="text-align: center;">Ждём вас в назначенное время. Напоминание придёт за 24 часа.</p>
            </div>
            <div class="bottom-action"><button class="btn-primary" onclick="goToScreen('screen-home', 'up')">Вернуться в меню</button></div>
        </div>

    </div>

    <script>
        let currentScreenId = 'screen-home';
        let isAnimating = false;
        let bookingData = { master: null, date: null, dateNum: null, time: null };

        // === ЛОГИКА ПЕРЕХОДОВ ===
        function goToScreen(targetScreenId, direction) {
            if (isAnimating || targetScreenId === currentScreenId) return;
            isAnimating = true;

            const currentScreen = document.getElementById(currentScreenId);
            const targetScreen = document.getElementById(targetScreenId);

            targetScreen.className = 'screen';
            currentScreen.className = 'screen';
            void targetScreen.offsetWidth; // Reflow

            if (direction === 'down') { currentScreen.classList.add('slide-out-up'); targetScreen.classList.add('slide-in-down'); }
            else if (direction === 'up') { currentScreen.classList.add('slide-out-down'); targetScreen.classList.add('slide-in-up'); }
            else if (direction === 'right') { currentScreen.classList.add('slide-out-left'); targetScreen.classList.add('slide-in-right'); }
            else if (direction === 'left') { currentScreen.classList.add('slide-out-right'); targetScreen.classList.add('slide-in-left'); }

            setTimeout(() => {
                currentScreen.className = 'screen';
                targetScreen.className = 'screen active';
                currentScreenId = targetScreenId;
                isAnimating = false;
            }, 500);
        }

        // === ВЫБОР ЭЛЕМЕНТОВ ===
        function selectMaster(card, name, spec) {
            document.querySelectorAll('.master-card').forEach(c => c.classList.remove('selected'));
            card.classList.add('selected');
            bookingData.master = name;
            document.getElementById('btn-masters').disabled = false;
        }

        function selectDate(card, day, num) {
            document.querySelectorAll('#screen-date .card').forEach(c => c.classList.remove('selected'));
            card.classList.add('selected');
            bookingData.date = day;
            bookingData.dateNum = num;
            document.getElementById('btn-date').disabled = false;
        }

        function selectTime(slot, time) {
            document.querySelectorAll('.time-slot').forEach(s => s.classList.remove('selected'));
            slot.classList.add('selected');
            bookingData.time = time;
            document.getElementById('btn-time').disabled = false;
        }

        function confirmBooking() {
            document.getElementById('confirm-master').textContent = bookingData.master;
            document.getElementById('confirm-date').textContent = `${bookingData.date}, ${bookingData.dateNum}`;
            document.getElementById('confirm-time').textContent = bookingData.time;
            goToScreen('screen-success', 'right');
            
            setTimeout(() => {
                bookingData = { master: null, date: null, dateNum: null, time: null };
                document.querySelectorAll('.master-card, .card, .time-slot').forEach(el => el.classList.remove('selected'));
                document.querySelectorAll('.btn-primary').forEach(btn => { if (btn.id) btn.disabled = true; });
            }, 500);
        }

        // === ЛОГИКА КАРУСЕЛИ ===
        const carousel = document.getElementById('mastersCarousel');
        const indicators = document.querySelectorAll('.indicator');
        let currentIndex = 0;

        // Отслеживание скролла (свайп)
        carousel.addEventListener('scroll', () => {
            const scrollLeft = carousel.scrollLeft;
            const cardWidth = carousel.offsetWidth;
            const newIndex = Math.round(scrollLeft / cardWidth);
            if (newIndex !== currentIndex) {
                currentIndex = newIndex;
                updateIndicators();
            }
        });

        function updateIndicators() {
            indicators.forEach((ind, idx) => {
                ind.classList.toggle('active', idx === currentIndex);
            });
        }

        // Клик по точке
        indicators.forEach((indicator, idx) => {
            indicator.addEventListener('click', () => goToSlide(idx));
        });

        // Переход к слайду (по точке или стрелке)
        function goToSlide(index) {
            const cardWidth = carousel.offsetWidth;
            carousel.scrollTo({ left: cardWidth * index, behavior: 'smooth' });
            currentIndex = index;
            updateIndicators();
        }

        // Стрелки навигации (для ПК)
        function scrollCarousel(direction) {
            const newIndex = currentIndex + direction;
            if (newIndex >= 0 && newIndex < indicators.length) goToSlide(newIndex);
        }
    </script>
</body>
</html>
