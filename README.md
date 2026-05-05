<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
    <title>Грузчики Барнаула | Профессиональные услуги</title>
    <!-- Font Awesome 6 (free) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #f5f7fc;
            color: #1e293b;
            line-height: 1.5;
            scroll-behavior: smooth;
        }

        .container {
            max-width: 1280px;
            margin: 0 auto;
            padding: 0 24px;
        }

        /* цветовая схема — надёжный синий + акцент */
        :root {
            --primary: #1e4a76;
            --primary-dark: #0f3a5c;
            --primary-light: #eef3fc;
            --accent: #f97316;
            --accent-dark: #ea580c;
            --gray-50: #f8fafc;
            --gray-200: #e2e8f0;
            --gray-600: #475569;
            --gray-800: #1e293b;
            --shadow-sm: 0 4px 12px rgba(0,0,0,0.05);
            --shadow-md: 0 8px 24px rgba(0,0,0,0.08);
            --radius: 20px;
        }

        /* Header / Навигация */
        .navbar {
            background: white;
            box-shadow: var(--shadow-sm);
            position: sticky;
            top: 0;
            z-index: 100;
            backdrop-filter: blur(2px);
            background: rgba(255,255,255,0.96);
        }
        .nav-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px 0;
            flex-wrap: wrap;
            gap: 16px;
        }
        .logo {
            font-weight: 800;
            font-size: 1.7rem;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, var(--primary) 0%, #0f4c71 100%);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
        }
        .logo span {
            background: none;
            color: var(--accent);
            background-clip: unset;
            -webkit-background-clip: unset;
        }
        .nav-links {
            display: flex;
            gap: 28px;
            align-items: center;
            flex-wrap: wrap;
        }
        .nav-links a {
            text-decoration: none;
            font-weight: 500;
            color: var(--gray-600);
            transition: 0.2s;
        }
        .nav-links a:hover {
            color: var(--primary);
        }
        .btn-call {
            background: var(--primary);
            color: white !important;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: 600;
            transition: 0.2s;
        }
        .btn-call:hover {
            background: var(--primary-dark);
            transform: scale(1.02);
        }

        /* Hero секция */
        .hero {
            padding: 60px 0 70px;
            background: linear-gradient(120deg, #ffffff 0%, #f0f4fa 100%);
        }
        .hero-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 40px;
            align-items: center;
            justify-content: space-between;
        }
        .hero-text {
            flex: 1;
            min-width: 280px;
        }
        .hero-badge {
            background: rgba(249,115,22,0.15);
            color: var(--accent-dark);
            display: inline-block;
            padding: 6px 14px;
            border-radius: 40px;
            font-size: 0.85rem;
            font-weight: 600;
            margin-bottom: 20px;
        }
        .hero-text h1 {
            font-size: 3rem;
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 20px;
            color: var(--gray-800);
        }
        .hero-text p {
            font-size: 1.2rem;
            color: var(--gray-600);
            margin-bottom: 32px;
            max-width: 550px;
        }
        .hero-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
        }
        .btn-primary {
            background: var(--accent);
            color: white;
            border: none;
            padding: 14px 32px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.2s;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            text-decoration: none;
        }
        .btn-primary:hover {
            background: var(--accent-dark);
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(249,115,22,0.3);
        }
        .btn-outline {
            background: transparent;
            border: 2px solid var(--primary);
            color: var(--primary);
            padding: 12px 28px;
            border-radius: 50px;
            font-weight: 700;
            text-decoration: none;
            transition: 0.2s;
        }
        .btn-outline:hover {
            background: var(--primary);
            color: white;
        }
        .hero-stats {
            display: flex;
            gap: 32px;
            margin-top: 40px;
        }
        .stat-item h3 {
            font-size: 1.8rem;
            font-weight: 800;
            color: var(--primary);
        }
        .hero-image {
            flex: 0.8;
            background: url('https://placehold.co/600x400/1e4a76/white?text=Грузчики+Барнаула') no-repeat center center/cover;
            border-radius: var(--radius);
            min-height: 280px;
            background-size: cover;
            box-shadow: var(--shadow-md);
        }

        /* Услуги */
        .section {
            padding: 70px 0;
        }
        .section-title {
            text-align: center;
            font-size: 2.2rem;
            font-weight: 800;
            margin-bottom: 16px;
        }
        .section-sub {
            text-align: center;
            color: var(--gray-600);
            margin-bottom: 48px;
            max-width: 700px;
            margin-left: auto;
            margin-right: auto;
        }
        .cards-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 30px;
        }
        .service-card {
            background: white;
            border-radius: 24px;
            padding: 32px 24px;
            text-align: center;
            transition: 0.25s;
            box-shadow: var(--shadow-sm);
            border: 1px solid #edf2f7;
        }
        .service-card:hover {
            transform: translateY(-6px);
            box-shadow: var(--shadow-md);
        }
        .service-icon {
            font-size: 2.5rem;
            color: var(--accent);
            margin-bottom: 20px;
        }
        .service-card h3 {
            font-size: 1.4rem;
            margin-bottom: 12px;
        }
        .price-tag {
            font-weight: 800;
            color: var(--primary);
            margin-top: 16px;
            font-size: 1rem;
        }

        /* Калькулятор */
        .calculator {
            background: white;
            border-radius: 32px;
            padding: 40px;
            box-shadow: var(--shadow-md);
            margin-top: 20px;
        }
        .calc-row {
            margin-bottom: 30px;
        }
        .calc-row label {
            font-weight: 600;
            display: block;
            margin-bottom: 12px;
        }
        input, select {
            width: 100%;
            padding: 14px 16px;
            border: 2px solid var(--gray-200);
            border-radius: 24px;
            font-size: 1rem;
            font-family: inherit;
            transition: 0.2s;
            }
        input:focus, select:focus {
            outline: none;
            border-color: var(--accent);
        }
        .calc-result {
            background: var(--primary-light);
            border-radius: 28px;
            padding: 20px;
            text-align: center;
            margin-top: 20px;
        }
        .calc-result span {
            font-size: 2rem;
            font-weight: 800;
            color: var(--accent);
        }

        /* Цены таблица */
        .price-grid {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            justify-content: center;
        }
        .price-item {
            background: white;
            border-radius: 24px;
            flex: 1;
            min-width: 220px;
            padding: 24px;
            text-align: center;
            box-shadow: var(--shadow-sm);
        }
        .price-item i {
            font-size: 2rem;
            color: var(--accent);
            margin-bottom: 12px;
        }
        .price-number {
            font-weight: 800;
            font-size: 1.8rem;
            color: var(--primary);
            margin: 8px 0;
        }

        /* Контакты */
        .contact-block {
            background: var(--primary);
            color: white;
            border-radius: 40px;
            padding: 48px 40px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 30px;
        }
        .contact-info h3 {
            font-size: 1.8rem;
            margin-bottom: 12px;
        }
        .contact-details {
            margin: 20px 0;
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        .contact-details a {
            color: white;
            text-decoration: none;
            font-size: 1.2rem;
            font-weight: 500;
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: rgba(255,255,255,0.2);
            padding: 10px 20px;
            border-radius: 50px;
            transition: 0.2s;
        }
        .contact-details a:hover {
            background: rgba(255,255,255,0.35);
        }
        .social-links {
            display: flex;
            gap: 20px;
        }
        .social-links a {
            background: white;
            color: var(--primary);
            width: 52px;
            height: 52px;
            border-radius: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.8rem;
            transition: 0.2s;
        }
        .social-links a:hover {
            transform: scale(1.07);
            background: var(--accent);
            color: white;
        }
        footer {
            background: #0a1a2c;
            color: #94a3b8;
            text-align: center;
            padding: 32px;
            font-size: 0.9rem;
        }
        @media (max-width: 750px) {
            .hero-text h1 { font-size: 2.2rem; }
            .nav-flex { flex-direction: column; }
            .contact-block { flex-direction: column; text-align: center; }
            .container { padding: 0 20px; }
        }
        button {
            background: none;
            border: none;
        }
    </style>
</head>
<body>
    <div class="navbar">
        <div class="container nav-flex">
            <div class="logo">Грузчики <span>Барнаула</span></div>
            <div class="nav-links">
                <a href="#services">Услуги</a>
                <a href="#price">Цены</a>
                <a href="#calc">Калькулятор</a>
                <a href="#contact">Контакты</a>
                <a href="tel:+79959081290" class="btn-call"><i class="fas fa-phone-alt"></i> Позвонить</a>
            </div>
        </div>
    </div>

    <section class="hero">
        <div class="container hero-grid">
            <div class="hero-text">
                <div class="hero-badge"><i class="fas fa-truck-moving"></i> Работаем в Барнауле без выходных</div>
                <h1>Профессиональные грузчики <br> с техникой и опытом</h1>
                <p>Аккуратно, быстро и за фиксированную цену. Подъём на любой этаж, такелаж, сборка мебели. Звоните — поможем!</p>
                <div class="hero-buttons">
                    <a href="tel:+79959081290" class="btn-primary"><i class="fas fa-phone"></i> Заказать грузчиков</a>
                    <a href="https://t.me/hovo755" target="_blank" class="btn-outline"><i class="fab fa-telegram"></i> Написать в Telegram</a>
                </div>
                <div class="hero-stats">
                    <div class="stat-item"><h3>200+</h3><p>довольных клиентов</p></div>
                    <div class="stat-item"><h3>15 мин</h3><p>среднее время подачи</p></div>
                    <div class="stat-item"><h3>24/7</h3><p>работаем по графику</p></div>
                </div>
            </div>
            <div class="hero-image" style="background-image: url('https://placehold.co/600x420/1e4a76/white?text=Грузчики+в+Барнауле'); background-size: cover;"></div>
        </div>
    </section>

    <section id="services" class="section">
        <div class="container">
            <div class="section-title">Что мы предлагаем</div>
            <div class="section-sub">Полный спектр услуг: от погрузки до сборки мебели. Работаем с ответственностью и гарантией сохранности.</div>
            <div class="cards-grid">
                <div class="service-card"><div class="service-icon"><i class="fas fa-dolly"></i></div><h3>Квартирный переезд</h3><p>Перевезём мебель, технику, коробки. Разгрузим, поднимем на этаж, расставим по местам.</p><div class="price-tag">от 800 ₽/час</div></div>
                <div class="service-card"><div class="service-icon"><i class="fas fa-building"></i></div><h3>Офисный переезд</h3><p>Деликатно разберем, упакуем оргтехнику и документацию. Без простоев.</p><div class="price-tag">договорная</div></div>
                <div class="service-card"><div class="service-icon"><i class="fas fa-weight-hanging"></i></div><h3>Такелажные работы</h3><p>Станки, сейфы, пианино, тяжёлое оборудование. Профессиональные ремни и ломы.</p><div class="price-tag">по запросу</div></div>
                <div class="service-card"><div class="service-icon"><i class="fas fa-couch"></i></div><h3>Сборка / разборка мебели</h3><p>Корпусная мебель, кухни, шкафы — аккуратно соберём после переезда.</p><div class="price-tag">от 500 ₽</div></div>
                <div class="service-card"><div class="service-icon"><i class="fas fa-trash-alt"></i></div><h3>Вынос мусора</h3><p>Вынесем строительный и бытовой мусор, старую мебель на утилизацию.</p><div class="price-tag">от 350 ₽/мешок</div></div>
                <div class="service-card"><div class="service-icon"><i class="fas fa-truck-ramp-box"></i></div><h3>Грузовое такси</h3><p>Собственный транспорт (газель, фургон) — доставим вещи в любую точку города.</p><div class="price-tag">от 550 ₽/рейс</div></div>
            </div>
        </div>
    </section>

    <section id="price" class="section" style="background: #f0f4fa;">
        <div class="container">
            <div class="section-title">Тарифы и цена в Барнауле</div>
            <div class="section-sub">Фиксированные расценки, без скрытых наценок. Минимальный заказ — 2 часа.</div>
            <div class="price-grid">
                <div class="price-item"><i class="fas fa-user"></i><div class="price-number">800 ₽/час</div><p>1 грузчик</p><small>Любые работы в пределах города</small></div>
                <div class="price-item"><i class="fas fa-users"></i><div class="price-number">1350 ₽/час</div><p>2 грузчика</p><small>Оптимально для квартирного переезда</small></div>
                <div class="price-item"><i class="fas fa-tools"></i><div class="price-number">1800 ₽/час</div><p>3 грузчика</p><small>Тяжёлая техника, офисы, склады</small></div>
                <div class="price-item"><i class="fas fa-elevator"></i><div class="price-number">+150 ₽/этаж</div><p>Подъём без лифта</p><small>За этаж выше первого</small></div>
                <div class="price-item"><i class="fas fa-boxes"></i><div class="price-number">бесплатно</div><p>Упаковочные материалы</p><small>Плёнка, скотч, коробки по запросу</small></div>
                <div class="price-item"><i class="fas fa-clock"></i><div class="price-number">24/7</div><p>Работаем в выходные</p><small>Праздники и ночь — по согласованию</small></div>
            </div>
        </div>
    </section>

    <section id="calc" class="section">
        <div class="container">
            <div class="section-title">Калькулятор стоимости</div>
            <div class="section-sub">Выберите параметры — получите примерную стоимость работ</div>
            <div class="calculator">
                <div class="calc-row">
                    <label><i class="fas fa-users"></i> Количество грузчиков</label>
                    <select id="workers">
                        <option value="1">1 грузчик</option>
                        <option value="2" selected>2 грузчика</option>
                        <option value="3">3 грузчика</option>
                    </select>
                </div>
                <div class="calc-row">
                    <label><i class="fas fa-hourglass-half"></i> Часы работы</label>
                    <input type="number" id="hours" value="2" min="1" max="12" step="1">
                </div>
                <div class="calc-row">
                    <label><i class="fas fa-stairs"></i> Подъём на этаж (без лифта)</label>
                    <select id="floor">
                        <option value="0">Лифт или 1 этаж (0₽)</option>
                        <option value="150">2 этаж (+150₽)</option>
                        <option value="300">3 этаж (+300₽)</option>
                        <option value="450">4 этаж (+450₽)</option>
                        <option value="600">5 этаж (+600₽)</option>
                        <option value="750">6 и более (+750₽)</option>
                    </select>
                </div>
                <div class="calc-row">
                    <label><i class="fas fa-truck"></i> Грузовое такси (при необходимости)</label>
                    <select id="taxi">
                        <option value="0">Без такси</option>
                        <option value="550">Газель / фургон (550₽)</option>
                        <option value="950">Борт с манипулятором (950₽)</option>
                    </select>
                </div>
                <div class="calc-result">
                    <div><i class="fas fa-ruble-sign"></i> Примерная стоимость: <span id="totalPrice">0</span> ₽</div>
                    <small style="display:block; margin-top:10px;">*точную цену уточняйте по телефону, учтём объём работ</small>
                </div>
            </div>
        </div>
    </section>

    <section id="contact" class="section">
        <div class="container">
            <div class="contact-block">
                <div class="contact-info">
                    <h3>Остались вопросы? <br> Свяжитесь с нами!</h3>
                    <p>Позвоните или напишите — наш менеджер Макс проконсультирует, рассчитает стоимость и подберет бригаду именно под вашу задачу.</p>
                    <div class="contact-details">
                        <a href="tel:+79959081290"><i class="fas fa-phone-alt"></i> +7 (995) 908-12-90</a>
                        <a href="https://t.me/hovo755" target="_blank"><i class="fab fa-telegram"></i> Telegram @hovo755</a>
                    </div>
                </div>
                <div class="social-links">
                    <a href="https://t.me/hovo755" target="_blank" aria-label="Telegram"><i class="fab fa-telegram"></i></a>
                    <a href="tel:+79959081290" aria-label="Phone"><i class="fas fa-phone"></i></a>
                    <a href="#" aria-label="WhatsApp" onclick="alert('Напишите нам в Telegram по номеру +79959081290. WhatsApp по этому же номеру.')"><i class="fab fa-whatsapp"></i></a>
                </div>
            </div>
        </div>
    </section>

    <footer>
        <div class="container">
        <p>© 2025 Грузчики Барнаула — профессиональные услуги грузчиков и такелажа. Работаем на территории всего города и ближайшего пригорода. Честные цены, опыт с 2015 года.</p>
            <p style="margin-top: 12px;"><i class="fas fa-map-marker-alt"></i> Барнаул, выезд по адресу | <i class="fas fa-clock"></i> Ежедневно с 7:00 до 23:00, круглосуточно по договорённости</p>
        </div>
    </footer>

    <script>
        // Калькулятор обновления
        const workersSelect = document.getElementById('workers');
        const hoursInput = document.getElementById('hours');
        const floorSelect = document.getElementById('floor');
        const taxiSelect = document.getElementById('taxi');
        const totalSpan = document.getElementById('totalPrice');

        function calcPrice() {
            let workers = parseInt(workersSelect.value);
            let hours = parseInt(hoursInput.value);
            if (isNaN(hours) || hours < 1) hours = 1;
            
            let hourlyRate = 0;
            if (workers === 1) hourlyRate = 800;
            else if (workers === 2) hourlyRate = 1350;
            else hourlyRate = 1800;
            
            let base = hourlyRate * hours;
            
            let floorCost = parseInt(floorSelect.value);
            let taxiCost = parseInt(taxiSelect.value);
            
            let total = base + floorCost + taxiCost;
            totalSpan.innerText = total;
        }

        workersSelect.addEventListener('change', calcPrice);
        hoursInput.addEventListener('input', calcPrice);
        floorSelect.addEventListener('change', calcPrice);
        taxiSelect.addEventListener('change', calcPrice);
        calcPrice();

        // Плавный скролл
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function(e) {
                const href = this.getAttribute('href');
                if (href === "#" || href === "") return;
                const target = document.querySelector(href);
                if (target) {
                    e.preventDefault();
                    target.scrollIntoView({ behavior: 'smooth' });
                }
            });
        });
    </script>
</body>
</html>
