# nexora
NEXORA — Technology made simple Visibility

<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>NEXORA — Technology made simple</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      background: #0b1424;
      color: #f1f5f9;
      font-family: Arial, sans-serif;
    }

    header {
      padding: 22px 7%;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 1px solid #23344b;
    }

    .logo {
      font-size: 27px;
      font-weight: bold;
      color: #55b9ff;
    }

    nav {
      display: flex;
      gap: 22px;
    }

    nav a {
      color: #cbd5e1;
      text-decoration: none;
    }

    .hero {
      text-align: center;
      padding: 75px 20px 45px;
    }

    .hero h1 {
      font-size: clamp(30px, 5vw, 48px);
      margin-bottom: 18px;
    }

    .hero p {
      color: #9db0c8;
      font-size: 17px;
      line-height: 1.6;
    }

    .sections {
      max-width: 1000px;
      margin: 20px auto 60px;
      padding: 0 20px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 17px;
    }

    .item {
      background: #172a42;
      padding: 25px;
      border: 1px solid #263e5a;
      border-radius: 15px;
      transition: 0.2s;
    }

    .item:hover {
      border-color: #55b9ff;
      transform: translateY(-3px);
    }

    .item h2 {
      color: #65bfff;
      margin-bottom: 10px;
      font-size: 19px;
    }

    .item p {
      color: #a9bcd3;
      font-size: 14px;
      line-height: 1.5;
    }

    .popular {
      max-width: 1000px;
      margin: 0 auto 60px;
      padding: 0 20px;
    }

    .popular h2 {
      margin-bottom: 20px;
    }

    .article {
      background: #172a42;
      border-radius: 12px;
      padding: 22px;
      margin-bottom: 12px;
    }

    footer {
      border-top: 1px solid #23344b;
      padding: 30px 20px;
      text-align: center;
      color: #8298b2;
    }

    @media (max-width: 600px) {
      header {
        padding: 18px;
      }

      nav {
        gap: 10px;
        font-size: 12px;
      }

      .sections {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">▣ NEXORA</div>
  <nav>
    <a href="#">Главная</a>
    <a href="#about">О проекте</a>
    <a href="#contacts">Контакты</a>
  </nav>
</header>

<section class="hero">
  <h1>Добро пожаловать в NEXORA!</h1>
  <p>Твой помощник в мире компьютеров и технологий.<br>
  Выбери, с чем мы можем тебе помочь.</p>
</section>

<main>
  <section class="sections">
    <div class="item">
      <h2>⚡ Тормозит ПК</h2>
      <p>Найдём возможную причину медленной работы компьютера.</p>
    </div>
    <div class="item">
      <h2>🛡️ Вирусы на ПК</h2>
      <p>Узнай, как обнаружить угрозы и защитить компьютер.</p>
    </div>
    <div class="item">
      <h2>🖥️ Сборка ПК</h2>
      <p>Разберёмся в комплектующих и их совместимости.</p>
    </div>
    <div class="item">
      <h2>🎮 Проблемы с играми</h2>
      <p>Разберём ошибки, вылеты и проблемы с производительностью.</p>
    </div>
    <div class="item">
      <h2>💾 Мало памяти</h2>
      <p>Узнай, как разобраться с местом на диске.</p>
    </div>
    <div class="item">
      <h2>📚 База знаний</h2>
      <p>Изучай компьютерные технологии простым языком.</p>
    </div>
    <div class="item">
      <h2>🔄 Драйверы и обновления</h2>
      <p>Информация об обновлении и настройке драйверов.</p>
    </div>
  </section>

  <section class="popular">
    <h2>🔥 Популярное сейчас</h2>
    <div class="article">7 способов ускорить Windows</div>
    <div class="article">Как распознать вирус на компьютере</div>
    <div class="article">Как выбрать видеокарту</div>
  </section>

  <section id="about" class="popular">
    <h2>О проекте NEXORA</h2>
    <p>NEXORA — твой помощник в мире компьютерных технологий.</p>
  </section>

  <section id="contacts" class="popular">
    <h2>Контакты</h2>
    <p>Скоро здесь появится форма обратной связи.</p>
  </section>
</main>

<footer>
  NEXORA © 2026 — Technology made simple
</footer>

</body>
</html>
